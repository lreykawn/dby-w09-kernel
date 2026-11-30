# 没碰屏幕却一直弹窗 —— 阵列首节点的孤立尖峰

2026-11-24 02:05 起，平板静置时每隔十几秒弹出一次「Restart to HarmonyOS」
确认框。本文记录定位过程与修法。结论：**触摸阵列第 0 行第 0 列（屏幕左上角）
每 20 s 左右冒出一个面积 1 个节点、峰值只比阈值高 8 点的孤立尖峰，解算成
(0,0) 的一次 10 ms 点击；桌面左上角正好放着「重启到鸿蒙」的图标，于是被反复
点开。**

## 1. 先把「弹窗」钉死

`journalctl _COMM=plasmashell` 里成对出现、每秒数次：

```
kf.service.services: KApplicationTrader: mimeType "x-scheme-handler/file" not found
QString::arg: 2 argument(s) missing in matepad-boot-harmonyos
QProcess::start: Process is already running
```

进程树确认弹窗本体：

```
12507  1535  /bin/sh /usr/local/bin/matepad-boot-harmonyos-gui
12514 12507  kdialog --title Restart to HarmonyOS --warningcontinuecancel ...
```

父进程 1535 就是 plasmashell —— 说明是**桌面上的图标被激活**，不是某个后台
服务在循环。截屏进一步印证：左上角第一个图标处于选中（蓝底）状态。

## 2. 再证明「没有持续触摸」

`libinput debug-events` 跑 6 秒，只有 10 行 DEVICE_ADDED，**零事件**。
所以不是鬼触持续按住，而是一次性的、极短的点击。

直接读 `/dev/input/event6`（`Novatek N9Z Touchscreen`）的 24 字节事件，
20 秒里抓到一段完整的按下-抬起，全程 10 ms：

```
4.62 ABS 57 101     <- ABS_MT_TRACKING_ID
4.62 ABS 58 37      <- ABS_MT_PRESSURE
4.62 KEY 330 1      <- BTN_TOUCH
4.62 ABS 24 37      <- ABS_PRESSURE（pointer emulation）
4.62 SYN
4.63 ABS 57 -1      <- 抬起
4.63 KEY 330 0
4.63 ABS 24 0
4.63 SYN
```

**没有 ABS_MT_POSITION_X/Y，也没有 TOUCH_MAJOR。** 这不是驱动没报：内核
`input_handle_abs_event()` 对「与槽位上次值相同」的 ABS 事件直接丢弃，而
槽位初值是 0 —— 只有触点坐标正好是 (0,0) 时才会出现这种"只有压力没有坐标"
的帧型。也就是说，**假触点钉在屏幕左上角第一个像素上**。

## 3. 根因在驱动里

`nvt_scan_contacts()` 的判据是「节点相对基线的偏移 > threshold(600)」，
8 邻域连通后取强度加权质心：

- `pressure = peak / 16`，实测 37~38 ⇒ **peak = 592~615**
- 面积 1 个节点（质心就是该节点，所以是 (0,0)）
- 周期约 20 s，从开机起持续存在

真手指在任何位置都至少激发 3 个相邻节点（中央实测 7~9，角落 3，见
`RESEARCH-TOUCH-EDGE-2026-11-24.md` 的模型）。**面积 1 个节点、峰值只比阈值
高十几点**，不可能是接触，是 AFE 基线长跑后的暂态漂移——首节点在阵列最角落，
参与解算的电极最少，基线最容易先漂。

这也解释了为什么之前没人报：图标本来就一直在左上角，这个点击每 20 s 落在
同一个像素上，功能上表现为"偶尔自己打开某个东西"，直到这次落在重启图标上
才变得刺眼。

## 4. 修法

在 `nvt_scan_contacts()` 丢弃「面积 ≤ `noise_area` 且峰值 < 1.25×阈值」的
区域：

```c
if (noise_area && area <= (int)noise_area &&
    peak < (int)(threshold + threshold / 4)) {
        noise_dropped++;
        dev_info_ratelimited(...);   /* r/c/peak/area */
        continue;
}
```

- `noise_area`（默认 1，可写）：0 关闭。
- `noise_dropped`（只读）：累计丢弃数，用来长期观察复发频率。
- 阈值取 1.25 倍是为了只吃"刚跨过阈值的单节点"：真实轻触的峰值随面积一起
  长（7~9 个节点时峰值远高于 750），不会被误杀。

## 5. 现场验证与遗留

热换模块（`rmmod` + `modprobe`，不重启）后：

- AFE 重新走启动校准，`AFE ready after 4 polls` / `AFE ready (attempt 1)`
- 连续观测 45 s + 120 s：`event6` **零事件**，`noise_dropped` 保持 0
- 触摸与笔两个 input 设备正常注册

**注意这一点**：模块重载会让 AFE 重新标定，现场立刻干净，所以"观测不到
ghost"不能证明抑制生效——抑制是给长跑以后（本次是开机 27 分钟后）准备的
保险。已在设备上挂 `/root/nvt-watch.py`（读笔桥的虚拟触摸屏 event10，每
5 分钟写一条心跳到 `/root/nvt-ghost.log`），跑够一小时再看 `noise_dropped`
是否增长，就能确认。

同时把 `~/Desktop/matepad-boot-harmonyos.desktop` 移到
`~/.local/share/applications/`：即使以后还有别的假触点落在左上角，也不会
再点到「重启到鸿蒙」。应用菜单里仍可启动。

## 6. 顺带查清的一件事

`matepad-pen.service` 注入的虚拟触摸屏 `DBY-W09 Touchscreen`（uinput）也
在发同样的 ghost。原因不是笔桥自己造的：`matepad-pen.py` 的 `TouchFilter`
把真实触摸节点几乎原样转发到 uinput，真实触摸的假触点被转发后又在
libinput 里成为第二个 touchscreen。根因修掉后两个设备同时干净。

笔桥本身在本轮排查中被临时停过一次（`systemctl stop matepad-pen`），
02:18 已恢复，`is-active` = active。
