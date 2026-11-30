# dby-w09-kernel

```
Copyright (C) 2026 The dby-w09 Project
SPDX-License-Identifier: GPL-2.0-only
```

![kernel](https://img.shields.io/badge/kernel-7.2.10-1f6feb?style=flat-square)
![arch](https://img.shields.io/badge/arch-arm64-1f6feb?style=flat-square)
![soc](https://img.shields.io/badge/SoC-SM8250-brightgreen?style=flat-square)

华为 MatePad 11（`DBY-W09`，SM8250）运行 Linux 的内核补丁集，基线为 Linux 7.2.10。

本仓库不包含内核源码树，没有 `arch/` 与 `drivers/`，只有 `patches/` 与 `docs/`。使用方式是取一份干净的 7.2.10 源码，按编号顺序应用这 46 个补丁。

## 目录

- [支持状态](#支持状态)
- [面板变体](#面板变体)
- [补丁集](#补丁集)
- [应用补丁](#应用补丁)
- [构建](#构建)
- [不支持的功能](#不支持的功能)
- [文档](#文档)
- [许可](#许可)
- [归属与致谢](#归属与致谢)
- [相关项目](#相关项目)

## 支持状态

判据、证据与验证过程见 [`docs/PARITY.md`](docs/PARITY.md)，附录 A 记录 31 条后来被推翻的早期结论。

| 子系统 | 状态 | 证据 |
|:--|:--|:--|
| 启动链 | 可用 | U-Boot + FIT，rootfs 位于 microSD，可换卡 |
| 显示 | 可用，30 / 60 / 120 Hz 运行时切换；四块面板变体自动识别 | vblank 实测 30.2 / 61.0 / 120.4 Hz |
| 背光 | 可用，10 bit，1023 级 | `panel0-backlight`，跨重启保持 |
| 触摸 | 可用，五点，支持掌拒 | NT36523，32×50 节点 |
| 手写笔 | 可用（坐标、压力、掌拒、橡皮） | HCI `0x55` 报文 108/s，压力上限 3937 |
| 电源键 / 音量键 | 可用（含 2.5 s、7 s、组合键） | 四项手势实机验证 |
| 音频输出 | 可用 | 四颗 TFA9874，TDM 16 位 |
| 麦克风 | 可用（四路模拟麦） | 峰值 120 / 130 / 130 / 137，PipeWire 默认源 |
| 摄像头 | 可用（前后置、对焦、长曝光） | 4200×3120 出图，CDAF 收敛 7.7 s |
| 视频硬解 | ≤ 720p | `h264_v4l2m2m` 720p 398 ms，固件上限 |
| WiFi | 可用 | `ath11k` 固件进 initramfs，probe 1.41 s |
| 蓝牙 | 可用，保留原厂 MAC | 5 台已配对设备 |
| GPU | 可用 | freedreno / Adreno 650 + KWin |
| CPU 调频 | 可用，三频域 | 1804 / 2419 / 2841 MHz，`schedutil` |
| 电池 / 充电 | 可用，含充电上限 `limit_pct` | 50–100，迟滞 3% |
| 休眠 | 可用（`deep`） | 睡 140.8 s，唤醒后 3 s 内重连 |
| RTC 闹钟唤醒 | 可用 | `rtcwake -m mem -s 60`，闹钟 +61 s 醒 |
| 传感器 | 加速度、环境光与色温、磁力计 | SLA1073SC |
| USB | 可用 | 冷启动 1.98 s 起 xhci，USB 3.1 SS root hub |
| 内部存储 | 可挂载（erofs 只读 / f2fs 读写） | `sda39` 8 个 APK，`sda40` 为 `/data` |
| DP Alt Mode | 已绑定，`card1-DP-1` 已注册 | 未接显示器实测 |

真机自检基线（`dby-repair --dry-run`，2026-11-23）：40 项正常，0 项修复，3 项跳过，1 项失败。失败项为 `docker run` 卡死，原因是 7.2.10 收紧了 overlayfs 参数校验，且 Docker 29 默认启用 containerd image store。设置 `{ "features": { "containerd-snapshotter": false } }` 可回退。该问题与移植无关。

### 面板变体

DBY-W09 出过四块屏。四块都是 1600×2560，porch 与时钟相同，但 DDIC 的初始化命令、关屏命令与识别页互不通用。发错一套表现为黑屏，不是花屏。

| 变体 | project id | on / off 包数 |
|:--|:--|:--|
| `110_20d` | `W2599Z1100` | 148 / 5 |
| `110_a09` | `W259AX1100` | 66 / 9 |
| `190_20d` | `W2599Z1300` | 173 / 5 |
| `290_20d` | `W2599Z2700` | 104 / 5 |

驱动按原厂的方式识别：切页后逐条读 DCS `0x00`–`0x09`，拼出 10 字符工程名与 project id 比对。先走 `0x22` 页，未命中再走 `0x0b` 页（只有 `110_a09` 用后者）。识别结果在首次 init 后锁定，resume 不重读：resume 时 DSI 读通道未必还通，读失败会把已认对的屏退回默认表。两轮都未命中则退到 `290_20d`。

自动识别猜错、上机黑屏时，用内核命令行强制指定：

```
dby_panel=190_20d
```

名字写错不阻止启动，退回自动识别。刷新率切换只在 `290_20d` 上启用：其余变体的页布局不同，发过去轻则无效重则花屏，而它们的表本身已按 60 Hz 配好。

## 补丁集

46 个补丁，编号分四段。

编号从 `0101` 开始而非 `0016`，因为 `0016`–`0021` 已被 [youzjuzi/dby-w09-kernel](https://github.com/youzjuzi/dby-w09-kernel) 使用。同目录下出现同号文件时，按 shell glob 顺序应用会得到一棵顺序错误的树，且不报错。百位分段可以直接看出边界。

### 0001–0015：基线

面板与 DSI 时序、ath11k 跳过校准、ADC 电池温度、ASoC 的 DMA / TDM、重启模式。

这 15 个补丁来自 youzjuzi/dby-w09-kernel，逐字节保留，与对方 `main` 分支按 blob SHA 逐个比对，0 差异。详见 [`docs/UPSTREAM-DELTA.md`](docs/UPSTREAM-DELTA.md)。

### 0101–0110：平台与驱动

| 补丁 | 内容 |
|:--|:--|
| `0101` | 触摸驱动 `novatek-n9z`：新增 5 个文件（驱动 4 个 + 绑定 1 个），修改 Kconfig 与 Makefile，+2,653 行。坐标取自 SLPI 的 AFE/SWR 链路，不走 I2C HID |
| `0102` | 充电与电量计 `dby-chg`、`dby-fg`、`mt5727` |
| `0103` | 背光 `rt8555_bl` |
| `0104` | PSCI 将 `SYSTEM_SUSPEND` 报告为 `deep` |
| `0105` | arm64 启用 `CMDLINE_EXTEND` |
| `0106` | 四路模拟麦采集与 USB-C DP 音频，含 `0x000102b5`、`0x000102b6` 两个须在流启动前下发的 AFE 参数 |
| `0107` | `ov13b10` 垂直翻转，`hi846` 修正 |
| `0108` | Venus 打印固件版本，抬高 EOS 空缓冲界（1.0.87 → 1.0.96） |
| `0109` | PCI qcom 宿主初始化失败时输出日志 |
| `0110` | `qcom_glink_smem` 无条件构建，避免 remoteproc 依赖断链 |

### 0111–0127：触摸与手写笔算法

17 个补丁，针对 `novatek-n9z` 的逐项收敛：轴映射、质心偏置、孤立尖峰、滑帧计数、形状判掌、每节点基线、按压内平滑、抬指冻结、首帧抑制、坏点簇与外环判据。

每个补丁对应 `docs/RESEARCH-TOUCH-*.md` 中的一份实测记录，包含修改前现象、判据与修改后的实测值。例如 `0123` 的抬指冻结阈值取 65% 而非 70%：正常按压时压力在 54–88 区间波动 ±20%，70% 会被波动误判，实测抬指帧全部落在 65% 以下。

### 0128–0131：suspend 合入、笔尖诊断、保持帧与面板变体

| 补丁 | 内容 |
|:--|:--|
| `0128` | 合入上游 `0016`–`0021`：typec 唤醒集、DSI 7 nm 的 C-PHY 时钟、面板 12 ms 偏置稳定（原 2 ms）、geni 串口挂起带宽、lpass 宏与 q6afe 的运行时投票。六条压成一条，逐字采用 |
| `0129` | `novatek-n9z`：`pen_diag=2` 输出笔尖门限的逐帧诊断值 |
| `0130` | `novatek-n9z`：整帧 0 触点的保持帧数 2 → 6，并加面积判据，避免抬手后粘住 |
| `0131` | `panel-novatek-nt36523`：按 project id 自动识别四块面板变体，见[面板变体](#面板变体) |

`0128` 与触摸补丁没有文件交集，编号在它们之后不影响应用结果。

## 应用补丁

```bash
# 准备干净的 7.2.10 源码树
cd linux-7.2.10
git init -q . && git add -A && git commit -qm baseline

# 按编号顺序应用，glob 顺序即编号顺序
for p in /path/to/dby-w09-kernel/patches/*.patch; do
    git apply "$p" || { echo "停在 $p"; break; }
done
```

`0001`–`0006` 是没有邮件头的裸 diff，`git am` 对它们报「补丁格式探测失败」。`git apply` 对两种格式都接受，整条链统一用它。需要在历史里逐条保留提交时，`0007` 及其后的补丁可改用 `git am`，它们带 `From:`、`Subject:` 与说明正文。

在 7.2.10 原始树上按上述顺序应用，46 个补丁全部通过，改动 47 个文件。

## 构建

构建需要三项本仓库之外的输入：

| 输入 | 位置 | 缺失后果 |
|:--|:--|:--|
| 板级 dts | `dby-w09-port/dts/`，构建树的 `dts/` 为软链 | 无法启动 |
| `defconfig` | `dby-w09-services/config/dby-w09.config` | 大量驱动不编译 |
| 厂商固件（adsp / slpi / venus / a650_zap） | 从设备提取 | 声卡、传感器、硬解不可用 |

```bash
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-

cp /path/to/dby-w09-services/config/dby-w09.config \
   arch/arm64/configs/dby_w09_defconfig

make O=../build dby_w09_defconfig
make O=../build -j"$(nproc)" Image dtbs
```

产物为单个 `Image` 与 `dtb`，由 U-Boot 的 `mkimage` 打包为 FIT（`/dby-w09-kubuntu.itb`）。

该设备没有 `/lib/modules`，所有驱动必须编入 `Image`。设为 `=m` 的驱动不会出现在设备上，依赖它的 consumer 会持续返回 `-EPROBE_DEFER`，日志为 `deferred probe pending (reason unknown)`。`dby-config-fix.sh` 用于收敛这一问题。

> [!WARNING]
> `.gitignore` 排除了 `*.img`、`*.dtb`、`*.ko`、`*-memory*.dtsi`。`*.dtb` 与 `*.ko` 是构建产物；`*.img` 含厂商固件，无再分发许可；`*-memory*.dtsi` 按单台设备生成，换设备需重测。

## 不支持的功能

以下功能不实现，原因见 [`docs/PARITY.md` 第十三章](docs/PARITY.md)。

| 项目 | 原因 |
|:--|:--|
| 1080p 以上硬解 | 固件 1.0.96 为上限；更换固件需合法来源，替换失败会同时失去 720p |
| 快充 SCP | 双端均缺 FSA9685 / RT9759 驱动与 SCP 直充框架 |
| NPU | 未配置 |
| 手写笔边缘倾斜补偿 | Linux 主线同样未实现；需要原始 AFE 信号，边缘偏差属于面板与固件特性 |
| hibernation | 主线文档记载启动期恢复失败，跟进会引入新故障 |

待硬件验证：DP Alt Mode 已绑定，无显示器可用于验证；磁吸键盘的 BlueZ HOGP 链路已补齐，缺物理键盘验证。

## 文档

`docs/` 共 32 篇，按前缀分为四类：

| 前缀 | 数量 | 内容 |
|:--|:--:|:--|
| `PARITY`、`UPSTREAM-DELTA` | 2 | 完整技术档案与参考基线差异 |
| `RESEARCH-*` | 24 | 单点实测记录：现象、判据、结论、被推翻的版本 |
| `HARMONY-*` | 3 | HarmonyOS 侧取证：笔协议、系统普查、TSA 反解 |
| `DESIGN-*` | 3 | 应用、品牌、安装器的设计稿 |

排障建议先读 `PARITY` 附录 A，其中记录了已被推翻的结论，可避免重复验证。

## 许可

内核补丁按 GPL-2.0-only 发布，全文见 [`LICENSE`](LICENSE)。各目标文件的 SPDX 标识逐条列于 [`THIRD_PARTY.md`](THIRD_PARTY.md)，取自 7.2.10 源码树，不由本仓库许可证推导。

## 归属与致谢

本仓库包含以下来源的内容：

| 内容 | 来源 | 处理方式 |
|:--|:--|:--|
| `0001`–`0015` | [youzjuzi/dby-w09-kernel](https://github.com/youzjuzi/dby-w09-kernel) | 逐字节原样保留，未做任何修改 |
| `0108` 固件版本阈值、`0106` 两个 AFE 参数 | svesnav/linux-dby-w09 与厂商下游内核 | 按 7.2.10 API 重写，未拷贝代码 |
| 板级 dts | 主线 SM8250 / PM8150 include 图 + 本项目板级部分 | 在 `dby-w09-port`，本仓不复制 |

`0101`–`0127` 为本项目原创。完整致谢名单见 [`ACKNOWLEDGEMENTS.md`](ACKNOWLEDGEMENTS.md)。

## 相关项目

| 仓库 | 关系 |
|:--|:--|
| `dby-w09-port` | 板级 dts、移植登记册、构建校验 |
| `dby-w09-services` | rootfs 侧系统层与生产 `defconfig` |
| `snowpath` | HarmonyOS 侧安装器 |

同一设备的其他独立移植：[CoWave-Fall/linux-on-arm-matepad11](https://github.com/CoWave-Fall/linux-on-arm-matepad11)、[svesnav/linux-dby-w09](https://github.com/svesnav/linux-dby-w09)。本项目与它们无代码共享。平板模式接口、RTC 唤醒思路、DP dtsi 结论参考了这两者，逐条出处记录在 `ACKNOWLEDGEMENTS.md`。

本项目与华为、HarmonyOS、MatePad、Qualcomm 无隶属关系。
