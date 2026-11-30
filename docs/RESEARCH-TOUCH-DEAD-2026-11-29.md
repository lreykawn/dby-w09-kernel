# 手触全死：旧驱动 .ko 配了新驱动的 threshold（2026-11-29）

## 症状
用户反馈「手触触屏死了」。自检 78 通过 / 2 失败（两项都是 KDE 遗留误报，见文末），
触摸项自检本身是绿的——**自检查的是「配置写在文件里」，不查「配置与运行的内核是否匹配」**。

## 排查链（每一条都是实测排除）

1. **笔桥服务**：`matepad-pen.service` active、NRestarts=0、fd 齐全。曾发现主循环在
   23:40 停写 trace（日志也停），重启笔桥恢复——但那是并行现象，不是根因。
2. **笔桥 trace**：`touch-trace` 只有表头，真实触摸点 2~3 下一帧都不写。
3. **系统级触摸**：uinput 虚拟触摸能聚焦终端、打字成功 → mutter/libinput/合成器都正常。
4. **中断**：`/proc/interrupts` 的 `nvt-n9z` 中断在你点屏时猛涨 → IRQ 在响应。
5. **独占读 event6**：停掉笔桥、自己 grab event6 读 8~10 s，`SYN_REPORT=0`、
   `ABS_MT_POSITION_X/Y=0` → **驱动根本没上报任何 input 帧**。
6. **驱动诊断**：
   - `dump_blob` 显示固定边缘噪声 blob（r=1,c=31 / r=5,c=2，peak 663~839，0.53 s 一次）；
   - `contact_diag=2` 显示真实手指全被切成 `area=1 seed=1` 单节点碎片（正常应 7~9 节点）。
7. **参数扫描全部无效**：threshold 300→600→700、noise_peak 800→1200、palm_lock_ms=0、
   dyn_baseline=0、pen_enable=0、touch_step_max=0，单独改任何一个都不恢复。
8. **根因**：`stat` 发现设备上的 `novatek-n9z.ko` 编于 **11-28 19:53**（无每节点动态基线），
   而本地源码 `novatek-n9z-afe.c` 改于 **11-29 03:52**（新加动态基线，底噪 ±68）。
   `/etc/modprobe.d/novatek-n9z.conf` 却按**新驱动**把 `threshold` 从 600 降到 300
   （注释写「600 是没动态基线时代的数值」）。旧驱动底噪 ±400，threshold=300
   低于底噪 → 真手指被当噪声吃掉，只剩零星单节点 → count 恒 0 → `event6` 无帧。

## 修复（已部署、已实测）

- `threshold=700`：真手指能过门限（trace 立刻出现 `n=1 max_axis=8`、真实坐标 675/825）。
- `noise_peak=850`：挡住 threshold 提高后一起过门限的边缘固定噪声点（peak 803~839），
  否则它们变成 (1575,73) 的永久幽灵触点，占住左上角。
- 实测 8 s：幽灵 0 帧、真触点正常、笔桥 NRestarts=0；自检「触摸/笔参数已落实」绿。
- 固化到 `/etc/modprobe.d/novatek-n9z.conf`（备份 `.bak-pre-threshold700`），
  下次 modprobe 加载自动生效。

**正解**（未做，需编内核）：把 11-29 的新驱动源码编成 `.ko` 装上，然后改回
`threshold=300 + noise_peak=800`。届时底噪 ±68、手指 7~9 节点、边缘噪声被 800 挡住，
才是这套参数设计时的完整形态。单独编模块必须带 `module.lds`。

## 附带发现：gnome-shell 抢 event6

排查中途发现 gdm 重建会话（为加载 GNOME Shell 补丁）后，libinput 会打开原始触摸节点
event6，与笔桥 EVIOCGRAB 竞争。已在 `79-matepad-pen-hog.rules` 给
`Novatek N9Z Touchscreen` 加 `LIBINPUT_IGNORE_DEVICE=1`，系统只该用笔桥合成的
`DBY-W09 Touchscreen`。重启 gdm 验证 event6 只剩笔桥持有。
该规则已加入 `dist/mk-bundle.sh` 抓取列表（原列表漏了它）。

## 自检 2 个 FAIL 的说明（非本次故障）

- 「移植层 2/53 文件不是当前版本」：设备上的 `matepad-pen.py` 和 service 是我们改过的
  （幽灵触点补丁 / 参数），自检按发行包原始 md5 比对，属预期。
- 「/etc/environment 有 QT_IM_MODULE」：自检脚本是 KDE 时代写的（maliit 那套），
  GNOME + IBus 迁移后 `QT_IM_MODULE=ibus` 是必需的，误报。

## 产物
- 设备配置：`/etc/modprobe.d/novatek-n9z.conf`（threshold=700 / noise_peak=850）
- 设备规则：`/etc/udev/rules.d/79-matepad-pen-hog.rules`（+Novatek ignore）
- 仓库：`dist/novatek-n9z.conf`、`dist/pkg/layer/etc/udev/rules.d/79-...`、
  `pub/dby-w09-kernel/pen/79-...`、`dist/mk-bundle.sh`
