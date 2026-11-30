# 手指点不中弹出菜单：mutter 的 touch_cancel + 我们自己的 GTK crossing 补丁

日期：2026-11-29

用户原话：**「截屏当前界面，为什么我点不了其他分钟」**——设置 → 电源 → 息屏
（延时下拉），手指点任何一项都没反应，列表直接收起。

最终确认是**两个独立的 bug 叠在一起**，两个都得修，缺一个都还是"点不中"。

---

## 1. 现象与首个证据

用真实触摸链路（写 `/dev/input/event6`，走 笔桥 → `event11` → mutter）
复现，`WAYLAND_DEBUG=1` 抓客户端协议：

```
wl_touch@10.down(23, ..., wl_surface@59, 0, 72.5, 174.5)   # 位置就在列表项上
wl_touch@10.cancel()                                        # 10 ms 后 compositor 取消
 -> xdg_popup@63.destroy()                                  # 客户端只能 popdown
```

`wl_touch.cancel` 是 compositor 主动发的 —— 客户端没有选择，收到 cancel 就只能
关掉 popup。鼠标走 `wl_pointer` 路径完全正常，笔走 tablet 路径也正常。

## 2. 第一层：mutter 46 把手指整批 cancel

### 2.1 调用链

```
xdg_popup.grab(seat, serial)
 -> meta_wayland_input_attach_event_handler(grab=TRUE)     meta-wayland-input.c
    -> clutter_stage_grab_input_only(stage, ...)
    -> clutter_grab_activate(grab)
       -> stage "notify::is-grabbed" 变真
          -> on_stage_is_grabbed_change()
             -> meta_wayland_input_sync_focus()
                -> invalidate_all_focus(INVALIDATE_FOCUS_FLAG_CANCEL_TOUCH)
                   -> meta_wayland_touch_cancel(seat->touch)   ← 整批取消
```

关键点：**这个 cancel 是 popup 自己打开的动作触发的**。mutter 为自己建的
input-only grab 发出 `is-grabbed` 通知，然后把自己的触摸序列掐掉。

`sync_focus()` 只有两个调用者：`on_stage_is_grabbed_change`（舞台 grab 变化）
和 `on_grab_revocation_change`（grab 被撤销）。

### 2.2 Ubuntu 只回移了上游修复的一半

上游 **47.3** 的 !4166「Fix touch-triggered popups being cancelled too early」
有两半：

| 上游改动 | noble 46.2-1ubuntu0.24.04.18 |
|---|---|
| `invalidate_all_focus` 对每个 sequence 走 handler 焦点链（`g_hash_table_get_keys` + 逐 sequence `invalidate_focus`） | 已回移 |
| `default_focus()` 里 `if (sequence)` 比对 surface 后才 cancel | **没回移，仍是 `return;`** |

于是"精确判定"那半不存在，`CANCEL_TOUCH` 就成了无差别打击。

**而且不能照抄上游那行**：46 的 `meta_wayland_seat_get_current_surface()` 对
sequence 分支直接返回 `meta_wayland_touch_get_surface(seat->touch, sequence)`
—— 即**已记录**的 surface，自我比较恒为真，`if (surface != ...)` 是空操作。

### 2.3 修法

46 的 touch 焦点在 `DOWN` 时由 hit test 一次定死（`clutter_stage_get_device_actor`），
没有 per-sequence 焦点可以重算。所以按"谁的 grab"分流：

```c
/* on_stage_is_grabbed_change */
if (input->grab && !clutter_grab_is_revoked (input->grab))
  meta_wayland_input_invalidate_all_focus (input, INVALIDATE_FOCUS_FLAG_DEFAULT);
else
  meta_wayland_input_sync_focus (input);
```

别的 actor 抓舞台、grab 撤销、touch 设备禁用 —— 这些场景照旧 cancel。

补丁：`userspace/mutter-touch-popup/mutter-46-touch-grab-no-cancel.patch`（35 行）。

### 2.4 结果：cancel 没了，但菜单还是点不中

```
wl_touch@10.down(96, ..., wl_surface@59, 0, 63.0, 58.0)
wl_touch@10.up(99, ...)          ← 序列完整了
 -> xdg_popup@48.destroy()        ← 但客户端还是自己销毁
```

## 3. 第二层：我们自己的 GTK 补丁把 popup 的焦点弄没了

`GDK_DEBUG=events` 抓到 GTK 内部事件序列：

```
GDK_TOUCH_BEGIN
GDK_LEAVE_NOTIFY      ← 凭空出现的"指针离开"
GDK_GRAB_BROKEN       ← GTK 认为自己的 grab 被打断
GDK_FOCUS_CHANGE
```

而 mutter 一个 `wl_pointer` 事件都没发（协议日志里 down 之后只有 `frame()`）——
**这些全是 GDK 自己合成的**。

来源是 `gdkseat-wayland.c`：

```c
static void
touch_handle_logical_pointer_crossing (GdkWaylandSeat *seat, GdkWaylandTouchData *touch, uint32_t time)
{
  pointer = gdk_wayland_device_get_pointer (GDK_WAYLAND_DEVICE (seat->logical_touch));
  if (pointer->focus == touch->surface)
    return;
  if (pointer->focus)
    emulate_touch_crossing (pointer->focus, ..., GDK_LEAVE_NOTIFY, ...);
  if (touch->surface)
    emulate_touch_crossing (touch->surface, ..., GDK_ENTER_NOTIFY, ...);
}
```

今天上午为了治「手指点过留 hover」（见 `RESEARCH-TOUCH-HOVER-…`），我们把
两份 `emulate_touch_crossing()` 的函数体**整个清空**了。副作用：GTK 的逻辑
指针永远搬不进 popup surface，`GtkPopover` 的 autohide / grab-notify 认为
手指按在 popup 外面 → 自己 popdown。

### 3.1 修法：按 surface 类型分流

```c
/* 两份 emulate_touch_crossing() 都加这一道 */
if (!G_TYPE_CHECK_INSTANCE_TYPE (surface, GDK_TYPE_POPUP))
  return;
```

普通控件照旧不发烧 hover（老问题不回来），popup 走原来的投递路径。

修好后的序列：

```
GDK_TOUCH_BEGIN
GDK_ENTER_NOTIFY     ← 有了
GDK_TOUCH_END
GDK_LEAVE_NOTIFY
GDK_GRAB_BROKEN      ← 在 END 之后，正常的关闭
```

## 4. 排查中踩的三个坑（都是自己的错）

### 坑 1：注入坐标语义反了，白查两小时"坐标偏移"

`touch6.py` 传的是**设备坐标**，而这块面板是竖装、AFE 行方向**从屏幕底部
往上**：

```
dev_x ∈ 0..1599 = 1600 − 屏幕物理 y
dev_y ∈ 0..2559 = 屏幕物理 x
```

我按 `dev_x = 屏幕 y` 传，于是每次都点到镜像位置，日志里表现为「同一屏幕点，
鼠标给 `(72.5, 174.5)`、触摸给 `(72.5, 33.5)`，x 一致 y 差 141」。当时已经
在推"mutter 的 y 轴变换有问题"，其实是我传错了。

**判据（现在写进工具的 docstring）**：鼠标移到同一屏幕点，`wl_pointer.enter`
与 `wl_touch.down` 的坐标必须**逐位相同**。不等就是注入的问题，别去查 compositor。

### 坑 2：据此做出的 A/B 是无效的

因为坐标全错，第一轮"换回原版 GTK4 一样失败"的结论**不成立**。修正坐标后
重做 A/B：

| | 触摸点菜单项 | 结果 |
|---|---|---|
| 原版 GTK4 `c194deda` | 点"新建文件夹" | ✅ 弹出对话框 |
| 我们全清空的 `ba3fbdf4` | 同一动作 | ❌ 菜单消失 |

结论 180 度反转 —— 问题是我们自己的补丁。

### 坑 3：`cp` 覆盖正在被映射的 `.so` = 连环崩溃

第一轮 A/B 用 `cp -p` 原地覆盖 `libgtk-4.so.1.1400.5`。同一个 inode 的页被
写坏，正在运行的 `xdg-desktop-portal-gnome` 先 core-dump（12:44:31），8 秒后
`gnome-shell` SIGSEGV，会话整个重启；换回去时又崩一次（坏 inode 仍在）。

**必须原子替换**：`cp 到同目录 .new → chown/chmod → mv -f`（rename 换 inode），
运行中的进程继续用旧 inode。两个安装脚本都已改。

## 5. 验收

设备：`libmutter-14.so.0.0.0` `1c18496e`（导出符号 927，与原版逐位一致，依赖
库无差异）+ `libgtk-4.so.1.1400.5` `f285659d`（5252 个导出符号，与旧补丁版
一致）。

| 动作 | 结果 |
|---|---|
| 纯触摸点「息屏」下拉 → 点「5 分钟」 | `gsettings idle-delay` **900 → 300**，界面显示 5 分钟 |
| 纯触摸点汉堡菜单 → 点「新建文件夹」 | 弹出对话框 |
| 纯触摸滑动页面（滚动到底部） | 正常 |
| 触摸点左侧导航切页 | 正常，无 hover 残留 |
| 触摸点「充电上限」下拉 → 点 80% | 下拉能选中（见下），但值回弹 |

「充电上限」回弹是另一个独立问题，日志写得很清楚：

```
cc-power-panel: WARNING: 设置充电上限失败：子进程已退出，代码 127
```

127 = 命令不存在。这个下拉的写入链路本来就没实现（`/sys/class/power_supply/`
下没有 `charge_control_end_threshold`，`dby-chg` 只暴露状态）。**与触摸无关**，
已列入待办。

验证后把 `idle-delay` 改回 900。

## 6. 遗留

- 「充电上限」的写入命令缺失（退出码 127），要么实现要么隐藏这个下拉
- mutter 补丁是 46 专用的过渡方案，Ubuntu 若回移其余一半可以退回上游原样
- `apt upgrade mutter/gtk4` 会覆盖两个库，升级后各自重跑安装脚本
