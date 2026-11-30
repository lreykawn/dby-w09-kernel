# GTK4 触摸点击后「上一行还亮着」——定位与修补（2026-11-29）

## 现象

文件管理器左栏（Nautilus places sidebar）先点 Documents、再点 Downloads：
Downloads 生效、右侧显示 Downloads 内容，但 Documents 那一行**仍然保持
选中样式的高亮底色**，看起来像两行同时被选中。

## 定位

### 1. 先排除输入层

`/sys/module/novatek_n9z/parameters/drop_palm_*` 全部为 0 —— 不是判掌误杀。
用户本人的真实点按（`tools/touch-probe.py` 被动探针记录）也没有丢触点。

### 2. 用一个最小 GTK 程序把「高亮」拆成状态位

`tools/gtk-tap-test.py`：一个 `GtkListBox` + 三行，**不看屏幕**，每次状态
变化直接打印每行的 `Gtk.StateFlags`：

```
STATE ready      [[0,true,false], [1,false,false], [2,false,false]]
STATE row-flags  [[0,false,false],[1,false,true], [2,true,false]]
                                      ↑ hover          ↑ selected
```

点第二行之后：`row2` 是 `SELECTED`，`row1` 却一直带着 `PRELIGHT`
（GTK 里 `PRELIGHT` 就是 CSS 的 `:hover`）。**两行同时"亮"的来源就在这**
—— 一个 selected、一个 hover，视觉上分不出来。

Nautilus 的 sidebar 用的是 `GtkListBox` + `GTK_SELECTION_SINGLE`
（`src/gtk/nautilusgtkplacessidebar.c`），单选模式下不可能有两行 selected，
所以多出来的那个必然是 `:hover`。

### 3. 在 GTK 源码里找到确切位置

`gtk/gtkmain.c` 的 `handle_pointing_event()`：

```c
    case GDK_ENTER_NOTIFY:
    case GDK_TOUCH_BEGIN:            /* 触摸按下：不合成 crossing */
    ...
      if (type == GDK_MOTION_NOTIFY || type == GDK_ENTER_NOTIFY)
          gtk_synthesize_crossing_events (..., GTK_CROSSING_POINTER, ...);
      else if (type == GDK_TOUCH_BEGIN) {
          gtk_window_set_pointer_focus_grab (...);
          set_widget_active_state (target, TRUE);
      }

    case GDK_TOUCH_END:
    case GDK_TOUCH_CANCEL:
      old_target = update_pointer_focus_state (toplevel, event, NULL);
      set_widget_active_state (old_target, FALSE);
      break;                          /* ← 只清 ACTIVE，PRELIGHT 留着 */
```

对比 `GDK_LEAVE_NOTIFY` 分支，那里是会调
`gtk_synthesize_crossing_events (GTK_CROSSING_POINTER, old_target, NULL, ...)`
把 `PRELIGHT` 清掉的。**触摸结束时没有这一步**。

触摸没有 hover 语义，指针（模拟的）却永远停在最后点的位置，于是那一行
的 `:hover` 一直保留到下一次真正的鼠标 motion 为止 —— 平板没有鼠标，
所以它会一直亮到下一次点击别处。

## 修补（两个 hunk，第二轮才补齐）

### 一、先补 TOUCH_END 的清理

在 `GDK_TOUCH_END / GDK_TOUCH_CANCEL` 分支补上和 LEAVE 分支同样的
crossing 合成：

```c
      gtk_synthesize_crossing_events (GTK_ROOT (toplevel), GTK_CROSSING_POINTER,
                                      old_target, NULL, x, y,
                                      GDK_CROSSING_NORMAL, NULL);
```

### 二、真正设 hover 的地方在 GDK 的触摸模拟

第一版只打了上面这一处，装完用户反馈「还是会 hover」。继续读源码发现：
`:hover` 根本不只在 motion 分支设。`gdk/wayland/gdkdevice-wayland.c` 的
`emulate_touch_crossing()` 会用**触摸设备**给触摸序列模拟一对
`GDK_ENTER_NOTIFY` / `GDK_LEAVE_NOTIFY`：

```c
      emulate_touch_crossing (touch->surface, NULL,
                              seat->logical_touch, seat->touch,
                              touch, GDK_LEAVE_NOTIFY, GDK_CROSSING_NORMAL, ...);
```

于是它走的是 `handle_pointing_event()` 的 ENTER 分支 → 合成 crossing →
`gtk_synthesize_crossing_events()` 的 IN 走查里无条件
`gtk_widget_set_state_flags (PRELIGHT)`。TOUCH_END 时清一次也压不住后面
这类事件（顺序、pointer-focus 记录都可能让 `old_target` 为 NULL）。

所以第二版直接掐源头：**触摸源不设 `:hover`**。

```c
static gboolean synth_skip_prelight = FALSE;
...
      if (crossing_type == GTK_CROSSING_POINTER && !synth_skip_prelight)
        gtk_widget_set_state_flags (widget, GTK_STATE_FLAG_PRELIGHT, FALSE);
...
              synth_skip_prelight = (gdk_device_get_source (device) == GDK_SOURCE_TOUCHSCREEN);
              gtk_synthesize_crossing_events (...);
              synth_skip_prelight = FALSE;
```

交叉事件本身照发，`GtkEventControllerMotion`、光标形状这些照常工作；
笔（`GDK_SOURCE_PEN`）和鼠标是真 hover，不受影响。

补丁文件：`userspace/gtk-touch-hover/gtk-4.14-touch-no-hover.patch`（4 hunk）。

## 构建与安装

目标机就是构建机（aarch64），从上游 tarball 构建，只替换 `libgtk-4.so.1`：

```sh
# 依赖（设备上）
apt-get install -y libdrm-dev sassc libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev

# 配置（对齐发行版：x11+wayland 后端，cups/gstreamer 打开，vulkan 关）
meson setup build2 --prefix=/usr --libdir=lib/aarch64-linux-gnu \
  -Dbuildtype=release -Dintrospection=disabled -Ddocumentation=false \
  -Dman-pages=false -Dbuild-tests=false -Dbuild-testsuite=false \
  -Dbuild-examples=false -Ddemos=false \
  -Dmedia-gstreamer=enabled -Dprint-cups=enabled -Dvulkan=disabled
ninja -C build2 gtk/libgtk-4.so.1.1400.5      # 8 核约 4 分钟
```

替换（**先备份，且备份必须放在库目录之外**）：

```sh
K=/usr/lib/aarch64-linux-gnu/libgtk-4.so.1.1400.5
mkdir -p /opt/gtkpatch/backup
cp -a $K /opt/gtkpatch/backup/libgtk-4.so.1.1400.5.orig
install -m 755 build2/gtk/libgtk-4.so.1.1400.5 $K
ldconfig
readlink -f /usr/lib/aarch64-linux-gnu/libgtk-4.so.1   # 必须是 ...1005
```

已验证：新库导出符号数 5252，与发行版原文件完全一致；`nautilus --version`
正常。

### 踩坑：ldconfig 把 SONAME 软链劫持到备份文件上

第一版装完 `md5sum` 看补丁版在位、进程也在跑，症状一点没变 —— 因为备份
文件名 `libgtk-4.so.1.1400.5.bak-pre-touchhover` **仍然匹配 `lib*.so.*`**，
`ldconfig` 把它当成另一个同 SONAME 的候选，重写了

```
libgtk-4.so.1 -> libgtk-4.so.1.1400.5.bak-pre-touchhover   # 原版库！
```

所有进程加载的都是原版。判定方法（别信 md5sum）：

```sh
readlink -f /usr/lib/aarch64-linux-gnu/libgtk-4.so.1     # 解析到哪个文件
stat -c %i /usr/lib/aarch64-linux-gnu/libgtk-4.so.1.1400.5
grep -m1 libgtk-4 /proc/$(pgrep -f nautilus | head -1)/maps   # 比的 inode
```

两边 inode 一致才算真的生效。备份统一挪到 `/opt/gtkpatch/backup/`。

## 回退

```sh
install -m 755 /opt/gtkpatch/backup/libgtk-4.so.1.1400.5.orig \
        /usr/lib/aarch64-linux-gnu/libgtk-4.so.1.1400.5 && ldconfig
```

| 文件 | md5 | 说明 |
|---|---|---|
| 发行版原文件 | `c194deda6ca6d5e51c74bd03ab8f6837` | 已与发行 deb 解出来的文件核对一致 |
| 第一版补丁（仅 TOUCH_END 清理） | `063f7529cd3f438b51458c8304fc164e` | 无效，可弃 |
| 第二版补丁（触摸源不设 hover） | `9d8bb7f00fc0eb391f5894597358679b` | **当前设备上这份** |
| 中间产物（首次构建关了 media） | — | 在 `/opt/gtkpatch/backup/*.bak-nomedia-firstbuild`，别拿来回退 |

## 注意

- **只影响新启动的进程**。已开的 GTK 应用要重启才生效（Nautilus 是
  D-Bus 激活的单实例，杀一次即可）。
- `apt upgrade` 升级 `libgtk-4-1` 会覆盖这个补丁，升级后要重打。
- media/cups 与发行版一致；vulkan 保持关闭（发行版也没有 glslc 依赖）。
- 这不是本设备专属的问题：任何触摸屏 + GTK 4.14 的 `GtkListBox` 都会这样，
  上游尚未修。

## 附：没能走通的一步

想用 uinput 新建触摸屏做无人值守验证，但 mutter 不转发这种设备的事件：
设备注册正常（`/proc/bus/input/devices` 可见，`udevadm` 报
`ID_INPUT_TOUCHSCREEN=1`、`PROP=2`），GTK 窗口却一个事件都收不到；
往笔桥已有的虚拟触摸设备（event11）直接写 evdev 也一样。所以最终的
行为验证只能上真机点一下。`tools/tap-uinput.py` 和 `tools/tap.py`
都留着，等以后把 mutter 的触摸屏→输出映射搞明白再用。
