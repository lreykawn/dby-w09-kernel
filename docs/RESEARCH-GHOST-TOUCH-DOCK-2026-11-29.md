# 应用网格里 dock 图标摸了没反应：幽灵触点（2026-11-29）

## 结论

不是 Ubuntu Dock、GTK、mutter 或触摸映射的问题。面板上留了一个**永久幽灵触点**，
笔桥把它当成一根一直按着的手指转发给宿主；再点第二下就变成双指手势，dock 图标的
ClickAction 直接不触发。已在笔桥里按「持续低面积」判据丢掉这种触点并部署到设备。

## 证据链

1. 当前界面是 GNOME 应用网格（2560×1600 横屏），左侧 Ubuntu Dock 有文件/帮助/回收站图标。
2. 用完整协议 B 触摸设备向面板 (1338,61)（= 横屏 dock 帮助图标）注入**单指**：能打开
   「Ubuntu 桌面指南」。同一位置用绝对鼠标点击也能打开。**shell 侧与坐标变换正常**。
3. 向面板 (1075,2124) 注入一个**保持按下、面积 0/8 抖动、压力 37** 的幽灵触点，
   再点同一个 dock 图标：**毫无反应**。这就是用户描述的症状。
4. 设备 `/dev/shm/touch-trace` 里恰好有这样的触点：同一 tracking id 在
   (1075,2124) 连续约 2 小时（616150 帧），`n=1`，`major` 在 0/8 之间抖，压力 37~38，
   坐标一字不变。事件源 `event6` 被笔桥 `EVIOCGRAB` 独占，所以外部 reader 看不到帧，
   但 trace 和 `event11` 都在持续发 `ABS_MT_TOUCH_MAJOR 0/8`。
5. 真手指在这块面板上的峰值 `area` 是 16~48（dock 点击段实测 32~48），与幽灵的 0/8
   差一个数量级，可以静态区分。

## 改动

`dist/pkg/layer/usr/local/lib/matepad/matepad-pen.py`：

- `TouchSlot` 增加 `ghost_since`；新 tracking id 时清零。
- `TouchFilter.end_frame()` 在压制判断之后、组装事件之前：活动槽若连续 400 ms
  满足 `major <= 12 且 press <= 80`，置 `blocked=True` 并释放宿主 tracking id；
  tracking id 一换就重新放行。正常轻触前几帧面积低不会触发，真手指会迅速升到 16+。

`make check-py` 通过；设备已装同一份文件（md5 `49792da2…`），备份留在
`/usr/local/lib/matepad/matepad-pen.py.bak-ghost-20261129`。

## 部署后自检

- `event11` 2 秒内不再吐任何 SYN 帧（幽灵已被丢掉）。
- `/dev/shm/touch-trace` 最新行 `n=0 max=0`（此前恒 `n=1`）。
- `systemctl show matepad-pen.service -p NRestarts` = 0，`ActiveState=active`，
  journal 无 Traceback / NameError。

## 待用户感知确认

硬件幽灵触点的产生原因尚未确定（可能是对象压在屏上或 IC 状态残留）。重启笔桥后
它已经消失；如果以后再次出现，桥会在 400 ms 内自动丢掉。请正常点一次 dock 图标确认。

## 排障备忘

- 判 trace 新旧只能用 `time.monotonic()`：本机它比 `/proc/uptime` 小约 4700 s
  （休眠不计入），拿 uptime 当时间戳会误判「trace 停更」。
- 要区分「shell 侧坏」还是「输入链路上游坏」，用 uinput 注入完整多点触摸设备
  （`tools/touchdev.py`）；鼠标注入走 `tools/absclick.py`。两者都正常时不要去改 Shell JS。
- 诊断期间往 `ubuntu-dock@ubuntu.com/dash.js` 插过的临时日志已从
  `/root/dash.js.bak-diag` 还原；临时扩展 `zkdiag@local` 已删除。
