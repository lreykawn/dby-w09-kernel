# DBY-W09 主线 Linux 移植 —— 完整技术档案

华为 MatePad 11（`DBY-W09`，SM8250 / Snapdragon 865）跑主线 Linux 的全部实测结论。

| 项 | 值 |
|:--|:--|
| 内核 | `7.2.10`（`~/src/k72/linux-7.2.10` + `~/src/k72/build`） |
| 发行版 | **Ubuntu 24.04.5 LTS (noble)** + Kubuntu，Plasma **5.27** Wayland，合成器缩放 2.25 |
| 根文件系统 | microSD（`mmcblk0p1`，ext4），内部 UFS 完全不动 |
| 引导 | U-Boot v2026.10 → `extlinux.conf` → 单个 FIT（`/dby-w09-kubuntu.itb`） |
| 当前镜像 | `85a13139`（stage2：DP + typec 栈全启用，2026-11-23 17:01）。上一版 `86d9bc3a`（无 DP）留作锚点 |
| 交付目录 | `~/src/k72/dist/` |
| 原厂归档 | `~/src/private/harmony-ref/`（700，不入 git，含蓝牙 link key） |

**判定原则**：一切结论必须在跑着的机器上取证（`dmesg` / `sysfs` / `debugfs` / 实测波形），
不接受「读代码猜」「上游说了所以应该是」。

**本文档的写法**：每个功能只保留**唯一现行结论**。历史上被推翻的判断不删，但统一折叠进
[附录 A](#附录-a已推翻的错误结论防重犯清单)，正文不再复述走弯路的过程。

## 目录

| 章节 | 内容 |
|:--|:--|
| [零](#零速览现在什么能用) | 速览：现在什么能用（一张表） |
| [一](#一上游四方对照与我们的位置) | 上游四方对照、归属前提 |
| [二](#二显示与输入) | 面板三档刷新率 · 触摸 · 手写笔 · 电源键 · 背光 |
| [三](#三音频) | 四喇叭输出 · 四路 AMIC 采集 |
| [四](#四摄像头) | 链路 · 色彩 · 翻转 · 噪点 · 对焦 · 开机时序 |
| [五](#五视频硬解venus) | Venus ≤720p |
| [六](#六传感器与环境自适应) | SEE sensor · 指南针 · 自动亮度 · 环境色温 |
| [七](#七电源电池充电休眠) | cpufreq · 电源模式 · 充电上限 · RTC · 休眠 |
| [八](#八无线-wifi--蓝牙--磁吸键盘) | WiFi 固件竞态 · 蓝牙 · MT5727 |
| [九](#九usbtype-c-角色与-usb3-冷启动) | reg 越界 · 冷启动 1.98 s · 救援单元 · DP Alt Mode |
| [十](#十内部存储与鸿蒙数据) | UFS 分区 · f2fs 老布局 · 加密证伪 · `dby-data` · Waydroid |
| [十一](#十一交付层dist) | 三条安装路径 · 固件提取 · 目录结构 · 自检 |
| [十二](#十二构建与部署) | 内核/DTS/FIT · 同源铁律 · 打包坑 |
| [十三](#十三还没做的和为什么不做) | 没做的，以及卡在哪 |
| [附录 A](#附录-a已推翻的错误结论防重犯清单) | 30 条已推翻的错误结论 |
| [附录 B](#附录-b上游项目索引) | 上游仓库与补丁集铁律 |

---

## 零、速览：现在什么能用

| 子系统 | 状态 | 关键证据 |
|:--|:--|:--|
| 启动链 | 可用 | U-Boot + FIT，SD 卡可换 |
| 显示 | **可用**，30/60/120 运行时切换 | vblank 实测 30.2 / 61.0 / 120.4 Hz |
| 背光 | 可用，10 bit / 1023 级 | `panel0-backlight`，跨重启记忆 |
| 触摸 | 可用，五点 + 掌拒 | NT36523，32×50 节点，满量程 1:1 |
| 手写笔 | 可用（坐标/压力/掌拒/橡皮） | HCI `0x55` 报文 108/s，压力到 3937 |
| 电源键/音量键 | 可用（含 2.5 s / 7 s / 组合键） | 四项手势实机验证 |
| 音频输出 | **可用**（上游缺项） | 四颗 TFA9874 + TDM 16 位修复 |
| 麦克风 | **可用**（四路模拟麦） | 峰值 120/130/130/137，PipeWire 默认源 |
| 摄像头 | **可用**（前后置 + 对焦 + 长曝光） | 4200×3120 出图，CDAF 收敛 7.7 s |
| 视频硬解 | **≤720p**（1080p 是固件上限） | `h264_v4l2m2m` 720p 398 ms |
| WiFi | 可用 | `ath11k` 固件进 initramfs，1.41 s probe |
| 蓝牙 | 可用，原厂 MAC | `XX:XX:XX:xx:xx:xx`，5 台配对已迁移 |
| GPU | 可用 | freedreno / Adreno 650 + KWin |
| CPU 调频 | 可用，三频域 | 1804 / 2419 / 2841 MHz，schedutil |
| 电源模式 | 可用（自编 ppd + qcom 驱动） | 三档实测改 governor 与 devfreq |
| 电池 / 充电 | 可用 + **充电上限 `limit_pct`** | 50–100，迟滞 3% |
| 休眠 | **可用（deep）** | 睡 140.8 s，唤醒 3 s 内重连 |
| RTC 闹钟唤醒 | **可用** | `rtcwake -m mem -s 60`：success=1，闹钟 +61 s，实际迟 2 s 醒，uptime 对账一致 |
| 传感器 | 加速度 / 环境光+色温 / 磁力计 | SLA1073SC + `mag` |
| 自动亮度 / 环境色温 | 可用（自研守护） | Night Color + CRTC gamma LUT |
| USB | **可用**，cold boot 1.98 s 起 xhci | USB 3.1 SS root hub |
| 内部存储 | 可挂（erofs 只读 / f2fs 读写） | `sda39` 8 个 APK，`sda40` = /data |
| 快充 SCP / NPU | 未做（见[第十三章](#十三还没做的和为什么不做)） | — |
| DP Alt Mode | **已启用并 bound**，`card1-DP-1` 已注册；**待插显示器实测**（无硬件） | 9.5 |

---

### 零·补：真机自检基线（2026-11-23 06:33，`dby-repair --dry-run`）

上面那张表是「设计上做到哪」，这一格是「**这台机器此刻实际怎么样**」。判据不是我说，
是设备上自己的 `dby-repair`（26 KB，12 阶段，收敛式、幂等、`--dry-run` 只读）：

```
结果：40 项本来就正常，0 项已修复，3 项跳过，1 项失败
```

| 阶段 | 结果 |
|:--|:--|
| 协处理器 | adsp / slpi `running`，`/dev/fastrpc-sdsp` 在；cdsp 设备树无节点（跳过） |
| WiFi 链路 | ath11k 就绪（`phy0` / `wlp1s0`） |
| 蓝牙 | 控制器 `XX:XX:XX:xx:xx:xx`，bluetoothd 在 |
| 音频 | `card0 = DBYW09`，DPCM 路由完整（含 `DEC0=SWR_MIC`） |
| 摄像头 | 三器件绑定（ov13b10 / hi846 / dw9714）+ 补绑服务 |
| 手写笔 | 坐标合成服务 + uinput 笔设备 + 模块 |
| 传感器 | sensord / autobright / SensorProxy 全在，`iio-sensor-proxy` 已屏蔽 |
| 性能与电源 | `governor=schedutil`，ppd 走 qcom 驱动 |
| 桌面会话 | plasmashell 加固、色温、loa-tabletd、按键转发、打字守护、托盘重排、外接屏恢复 |
| 时钟 | RTC 正常（2026-11-23 06:33 UTC），NTP 开 |
| 其它 | 震动马达已注册、smartd 已屏蔽 |
| 通用能力 | swap 4 G、fstrim、`vm.max_map_count` 都对；**docker 容器起不来（唯一红灯）**；zram 未配（可选） |

**唯一红灯：`docker run` 卡死不返回**（`alpine` / `hello-world` 都一样，daemon 本身健康）。

```
overlayfs: option "volatile" is meaningless in a non-upper mount, ignoring it.
overlayfs: at least 2 lowerdir are needed while upperdir nonexistent
```

根因是 **7.2.10 的 overlayfs 参数校验变严 + Docker 29 默认开了 containerd image store**
（`Storage Driver: overlayfs`、`containerd-snapshotter=true`）。containerd 挂只读层时传了
`volatile` 却不带 `upperdir`，被新内核直接拒。这不是平板移植问题，是「新内核 + 新 docker」
的通用兼容问题。修法二选一：

```jsonc
// /etc/docker/daemon.json —— 退回经典 overlay2
{ "features": { "containerd-snapshotter": false } }
```
或升级 containerd 到不再传 `volatile` 的版本。**注意 12.3 那张 CONFIG 表里已经补了
`VXLAN`/`IPVLAN`/`DUMMY`**，所以换成 overlay2 之后容器网络能直接用。

**FIT 快照现状**（`dby-rollback`）：17 个快照，全部 `good`，最新
`20261123-030104-7.2.10-86d9bc3a`。这就是「改坏了能退回哪」的答案。

---

## 一、上游四方对照与我们的位置

**⚠️ 归属前提**：这四个仓库**都不是我们的**，也**不是用户维护的**，全部是从 GitHub 下载
用于学习/借鉴的第三方项目（`~/src/*-main` 的 `-main` 后缀就是「仓库名-分支」的 zip 解包）。
我们自己产出的只有 `~/src/k72/{linux-7.2.10, build, dist}` 与 `~/src/private/`。
**不要把别人的 README/补丁署名当成我们的成果。**

| 上游 | 内核 / 发行版 | 强项 | 缺项 |
|:--|:--|:--|:--|
| `youzjuzi/dby-w09-{linux,kernel,uboot}` | 7.2.10 / Ubuntu + GNOME | SD 安装器、设备包更新/回滚、安全模式、seed 编辑器 | 笔、摄像头、传感器、快充 |
| `CoWave-Fall/linux-on-arm-matepad11` | 7.3.1 / Arch + Plasma 6 | 磁吸键盘 MT5727、笔橡皮、RTC 闹钟、15 点触摸校准、libssc 色温 | 音频、摄像头、硬解、NPU、快充 |
| `svesnav/{kubuntu-dby-w09,linux-dby-w09}` | 7.0 / Kubuntu | USB-C **DP Alt Mode + HDMI 音频**、Venus EOS 修复、摄像头、麦克风 | RTC 闹钟、快充 |
| **本机** | 7.2.10 / Kubuntu 24.04 | 音频、摄像头全链路、自动加载 Venus、充电上限、S2RAM 实证、dby 工具链 | 见表 |

我们的内核树 = `youzjuzi` 的 7.2.10 补丁集（`0001–0015`）+ 我们自己加的
（摄像头两补丁、从 CoWave-Fall 移植的 `psci-s2ram`、`dby-chg.limit_pct`、面板私有序列、
`phdc`/`regulator` 若干）。

**「反超」要分清对象**：音频/摄像头/硬解只对 CoWave-Fall 成立，相对 svesnav 只是打平。

### 1.1 同行对比：逐条核过、逐条处理（2026-11-23）

2026-11-23 把「我们是不是比同行拉」这件事逐项查了一遍，**其中三条经不起查、两条是我自己说错的**。
下面这张表记录处理结果，不护短。

硬件功能上我们基本在第一档，按「能不能立刻补」排序：

| # | 项 | 谁做到了 | 我们的实际状态 | 差多少 |
|:--|:--|:--|:--|:--|
| 1 | **DP Alt Mode** | svesnav（7.0，`usb/` 四个文件全实测） | **已启用（2026-11-23 17:00）**：照抄作者 DTS，但去掉 `&mdss_dp_out` 的 `remote-endpoint`（7.2 把 DP 改成 DRM bridge，那条连线会让 DP 陷进永不闭合的 bridge 链，静默 `-EPROBE_DEFER`，顺带把 panel 电源拖死 → 黑屏）。stage1 `4fd2d1f8` 只开控制器 ✅；stage2 `85a13139` 加回 typec 栈后 TCPM/redriver/FSA4480 全绑上、`card1-DP-1` 已注册 ✅ | **只差插一台 USB-C 显示器实测出图**（当前无硬件）。DP 侧 HDMI 音频仍未启用，按计划最后单独上。详见 `RESEARCH-DP-UPSTREAM-SVESNAV-2026-11-23.md` |
| 2 | **磁吸键盘 HOGP** | CoWave-Fall（Arch 实测可用）、svesnav（也带 `hog-ccc-read-error.patch`） | **已补完（2026-11-23）**。① 从 `apt-get source bluez`（5.72-0ubuntu5.8）打 `hog-ccc-read-error.patch`（零偏移），`dpkg-buildpackage` 出 deb 装上，`strings bluetoothd \| grep -c "enabling notifications anyway"` = 1，8 台配对设备全在；② `mt5727-bt-link.sh` 硬编码的 `/usr/bin/rfkill` 在 Ubuntu 24.04 不存在（在 `/usr/sbin`），改成显式 PATH + 裸命令，服务从 `status=127` 变成 `SUCCESS`；③ udev 链路已确认完整（驱动 `mt5727.c:861` 发 `MT5727_EVENT=accessory_present`） | **代码与链路清零，只缺物理键盘** |
| 3 | **充电 LED（红充/绿满）** | svesnav（写进 README，用户态服务） | **内核驱动做的，而且已经在工作**：`dby-chg.c:878` 注册 `dby-chg-red` / `dby-chg-green` 两个 trigger，`chg_led_update()` 按 `online` + `capacity>=90` + `capacity<10` 出红/绿/橙。实测 `trigger=[dby-chg-green]`、`green:charging=240`。svesnav 那个用户态服务在我们这里是**多余而且冲突**（写 `trigger=none` 报 EBUSY），已 `disable` | **不落后，反而更靠内核**。原 service 的 `ConditionPathExists` 写的是 7.0 的节点名（`battery`/`leds/red`），在 7.2.10 上永不满足 → 一直是 inactive，所以从来没干扰过 |
| 4 | **触摸分段线性校准** | CoWave-Fall（3×3 = 9 点） | **我们更细：5×7 = 35 点**。`novatek,x-calibration` 5 个拐点（0/49/794/1495/1600），`y-calibration` 7 个（0/71/687/1304/1900/2507/2560）。CoWave 的 patch 里只有 3 个拐点 | **不是落后，是领先**。但仍未上机验证，且注释写明这组值只对 `NT36523_THP1300` 固件有效，换固件必须重测 |
| 5 | **RTC 闹钟唤醒** | CoWave-Fall（`deep` + RTC 闹钟实测） | **已实测通过（2026-11-23 17:12）**：`rtcwake -m mem -s 60` → `success=1`、`fail=0`、`failed_resume=0`，闹钟设 +61 s 实际迟 2 s 醒，`pm8xxx_rtc_alarm` 中断 2→3，`uptime` 597→677 与 epoch 一致。前提是 7.4 的 SDAM `rtc_offset` 已补（旧结论「RTC 定时唤醒不可用」作废） | **不落后**，与 CoWave 同档；额外在 DP 镜像下验过，醒来面板 1/1/1/1、`deferred` 空 |
| 6 | **hibernation** | CoWave-Fall（实验：保存/读取可用，启动期恢复失败） | 内核支持：`/sys/power/state` = `freeze mem disk`，`/sys/power/disk` = `[shutdown] reboot suspend test_resume`。但要真开还得把 `/swapfile` 从 4 G 扩到 ≥ 9 G（RAM 7.4 G），并给 initramfs 加 resume，再解决 resume_offset | **严格说不算落后**：CoWave 自己写的是「启动期恢复失败」，等于做了也用不了。我们只是没去碰一个已知会坏的东西 |

**另一半落后不在硬件，在交付工程**——这块差距比上面任何一条都大：

| 能力 | svesnav | youzjuzi | 我们 |
|:--|:--|:--|:--|
| 鸿蒙侧装机 App | ✅ `dby-w09-installer` | ✅ SD 安装器 | ❌ |
| 从零构镜像 | ✅ `debootstrap` + `xz -9` + 自动 grow | ✅ bundle/rootfs 构建器 | ❌ 只有 `dby-setup.run` 增量部署 |
| CI / 发布流水线 | ✅ Actions + 自建 runner + 分卷 manifest | ✅ | ❌ |
| apt 仓库与签名 | ✅ `packaging/`（keyring/pref/sources/publish） | ✅ 设备包更新/回滚 | ❌ |
| 安全模式 / seed 编辑器 | ❌ | ✅ | ✅ `dby-safe-mode`（部分） |
| 内核快照回退 | ❌ | ✅ 包级回滚 | ✅ `dby-rollback`（17 个 good 快照，镜像级） |

也就是说：**「用」的层面我们不差，甚至更全；「装给别人用」的层面我们是三家最弱的。**

还有一条容易漏的：**CoWave 的内核是 7.3.1，我们 7.2.10**。版本上落后一个次版本，
但我们的增量补丁（摄像头两补丁、`dby-chg.limit_pct`、面板序列）他们也没有。

**我们真正独有的只有三项**：`limit_pct` 充电上限（三家都没有，CoWave 明确写"尚未实现"）、
四路 AMIC 麦克风、三档刷新率**运行时**切换（不是开机选一次）。

---

## 二、显示与输入

### 2.1 面板与三档刷新率

面板 1600×2560，内部刷新率由面板寄存器 `0x23`（页 `0x2a`）决定，主机时序必须同步改，
否则撕裂或黑屏。厂商三条命令只差一个字：**`0x0e`=30 Hz、`0x0c`=60 Hz、`0x0d`=120 Hz**，
位置在初始化序列第 24 条。

三档共用 **584849 kHz** 像素时钟，只改垂直总计：

| 档位 | VFP | vtotal | 算式 |
|:--|--:|--:|:--|
| 120 Hz | 26 | 2827 | 1724 × 2827 × 120 / 1000 |
| 60 Hz | 2853 | 5654 | 1724 × 5654 × 60 / 1000 |
| 30 Hz | 8507 | 11308 | 1724 × 11308 × 30 / 1000 |

实现要点：

1. `dby_w09_modes[]` 三元素 + `num_modes = ARRAY_SIZE()`，`get_modes` 全列；
2. `refresh_hz` 参数语义从「唯一档」改为「首选档」（打 `DRM_MODE_TYPE_PREFERRED`）；
3. `dby_w09_send()` 第 24 条不再写死，改为读当前 CRTC 的 `adjusted_mode` 算 vrefresh。
   **时机是对的**：DRM 在 `pre_enable` 之前已换入新 CRTC 状态，而 `init_sequence`
   在 `nt36523_prepare()` 里跑。

验证（不看 KWin 报数，直接等 vblank）：

```sh
kscreen-doctor -o                 # Modes: 0:1600x2560@120*!  1:...@60  2:...@30
matepad-display refresh 60        # 封装好的切换
```

| 切到 | 等 N 个 vblank | 实测 |
|:--|:--|--:|
| mode.2 (30) | 30 / 0.992 s | **30.2 Hz** |
| mode.1 (60) | 60 / 0.984 s | **61.0 Hz** |
| mode.0 (120) | 120 / 0.997 s | **120.4 Hz** |

> 解析 `kscreen-doctor -o` 前必须先剥 ANSI 颜色码（`0:\e[01;32m1600x2560@120*\e[0;0m!`），
> 否则正则漏掉当前档。`/proc/interrupts` 里的 `msm_mdss` 不是 vsync，恒为 0，别当指标。

### 2.2 触摸：AFE 在原厂是用户态，我们搬到内核

从鸿蒙侧（`adb` + Magisk root）看到的分工：

| 层 | 原厂 | 我们 |
|:--|:--|:--|
| 总线 | SPI `spi0.0` | 同 |
| IC | **dual NT36523**（双片各驱半屏） | NT36523 |
| 内核 | 只做 SPI 搬运 + 中断 + `/dev/thp` | 自己做 AFE 与坐标解算 |
| AFE | 用户态 `/vendor/lib64/libthp.so`（`aptouch_daemon`） | `novatek-n9z-afe.c` |
| 上报 | `input_mt_wrapper` | 直接 input |

**分辨率差 8 倍**：原厂 `ABS_MT_POSITION_X max 12799`（=1600×8）、`Y max 20479`
（=2560×8）、tracking id 到 9（10 指）。我们的笔路径按 `raw/8` 换算，手指是整数像素
（量化误差 0.06%，肉眼不可见，不追）。

**「4 秒触摸空窗」不是我们的 bug。** 原厂日志显示 `THP_AFE_STATUS_SOS = true → Reset`，
之后 `set wait time 1417 ms` —— 亮屏后故意屏蔽上报 1.4 s。这是 NT36523 AFE 每次上电/
亮屏都要重新自校准的固有行为，原厂靠用户态等，我们内核态没有「等 AFE ready」的逻辑。
**注意这是偶发现象（约 10% 亮屏周期），单次测不出来**，要验证得重复几十次。

**抗干扰是 THP 功能位**（`thp_project_id_match_rules.xml`）：bit6 `MULTI_FREQ_NOISE`
（按噪声切扫描频点）、bit12 `CHARGER_ON_LINE`（充电器在线抗干扰）。我们固定频点，
所以「插充电器时抖动/笔飘」原厂会自动规避、我们不会。**这是真实缺口，但优先级低。**

**笔边缘补偿已实现**，不是做不到：`novatek-n9z-afe.c` 用鸿蒙侧 1599 帧真值拟合出
`raw/8` 仿射映射（X: `0.390453·q + 1205.46`，Y: `0.408203·q − 297.45`），另有
`pen_x_off` / `pen_y_off` 像素级微调、`pen_diag=1` 打印每帧振幅。剩下只是标定。
详见 `HARMONY-REF.md` 第五节。

### 2.3 手写笔

- **坐标**：面板 `Novatek N9Z Stylus`，`x 0..1599`、`y 0..2559`（`raw/8` 映射）。
- **压力**：不走 hidraw，走 **BLE HCI 监听通道**的 `0x55` 报文 `f0` 字段（0=悬停），
  实测 108 报文/秒，最大压到 3937（上游标 4095，差 4%，可能只是笔固件上报范围）。
  这样不需要给 BlueZ 打补丁。
- **掌拒**：`pen/matepad-pen.py` 接管触摸设备重建 MT 帧 —— 笔接触期间丢弃手指事件，
  并把当时已按下的接触锁到它自己抬起为止。
- **橡皮**：原厂是笔身轻点 → 笔的键盘节点发 `KEY_F20`。本机同一节点已被
  `matepad-pen-bluez.service` 占用（F20 → `Ctrl+Shift+E/P`），所以两者**必须二选一**：

```sh
# 要用轻点切橡皮
sudo systemctl disable --now matepad-pen-bluez.service
sudo systemctl edit matepad-pen.service          # ExecStart 末尾加 --eraser
```

`--eraser` 的识别规则：两组 F20 间隔 2–15 ms 算一次轻点，100 ms 内合并 →
翻转 `BTN_TOOL_RUBBER`。**当前状态：已启用（`--eraser` 已在 service 里）**。

> 合成出的 tablet 必须给 `ABS_X/ABS_Y` 填 `resolution`（10 units/mm），否则 libinput
> 整块丢弃设备，表现为「帧在发、屏幕上毫无反应」。排查：
> `libinput list-devices | grep -A6 'DBY-W09 M-Pencil'` 看有没有 `Capabilities: tablet`。

### 2.4 电源键与音量键

上游另起 `dby-powerkeyd` 独占 `pm8941_pwrkey` 再用 uinput 还回音量键；本机不行 ——
`matepad-volkeys` 早已 `EVIOCGRAB` 独占 gpio-keys / `pm8941_resin` / `pm8941_pwrkey` /
`matepad-cover`，还要管音量键方向交换、合盖熄屏、唤醒抑制误触、写
`/run/matepad-orientation`。两个进程抢同一批设备，后起的只会拿到 `Device or resource busy`。

所以策略并进 volkeys 自己的事件循环（`sound/volkeys/matepad_volkeys.c`）：

| 手势 | 行为 |
|:--|:--|
| 短按 | 按下不转发，松手补一个 tap（press+release），PowerDevil 的 `powerButtonAction` 照旧 |
| 按住 2.5 s | `org.kde.LogoutPrompt` 弹「离开」；greeter/无会话时 `systemctl poweroff --no-block` |
| 按住 7 s | `sync()` 后 `systemctl reboot --force --force` |
| 电源 + 音量（300 ms 内） | 吞掉音量键，按用户身份跑 `/var/lib/loa/powerkey.conf`（默认 `spectacle -b -f`） |
| 息屏时按下 | 立刻发 `tap(KEY_WAKEUP)` 唤醒，松手不再转发；2.5/7 s 计时照跑 |

**照搬会静默失败的坑**：Plasma 5.27 的 `org.kde.LogoutPrompt` 只有
`promptLogout/promptReboot/promptShutDown`，**没有 `promptAll`**。代码先试 `promptAll`，
失败退 `promptLogout`。

两个实现细节：

- 父进程 `signal(SIGCHLD, SIG_IGN)` 自动收尸，但子进程要 `popen(loginctl)` 判断会话类型，
  必须在 fork 后先 `signal(SIGCHLD, SIG_DFL)`，否则 `pclose` 拿不到退出码。
- 降权执行不能靠 `runuser`（不带 `XDG_RUNTIME_DIR`，连不上 D-Bus），要自己拼
  `XDG_RUNTIME_DIR` / `DBUS_SESSION_BUS_ADDRESS` / `WAYLAND_DISPLAY`（扫
  `/run/user/<uid>/wayland-N` 取最小号）/ `HOME`，再 `setgid` + `setuid`。

回退：drop-in 里 `Environment=MATEPAD_POWERKEY=0` 退回纯转发；
`MATEPAD_POWERKEY_DIALOG_MS` / `_REBOOT_MS` 调门槛。

### 2.5 背光与「不记忆」的真凶

硬件背光是 **10 bit / 1023 级**；原厂 sysfs 的 3932 只是软件刻度
（`bl_level=1603 → 寄存器 417`）。我们不需要改。

现象：每次重启都是满亮，用户偏好 70–85% 也照样满亮；若上次是自动亮度，开机后也不跟环境变。

日志暴露了真相：**记忆本身是对的，恢复也真的执行了，一秒后被别人覆盖**。

```
11:41:43  systemd-backlight@backlight:panel0-backlight  恢复背光到 564
11:42:01  matepad-autobright: restore manual brightness 71%
11:42:02  matepad-autobright: manual brightness 100% remembered   ← 1 秒后被改
```

写入者没追到具体进程（powerdevil 的 `BrightnessControl` 读的是硬件实际值，kscreen 5.27
输出配置里也没 brightness 字段），但它只在会话起来那一刻写一次（手动设 600 后观察 8 s 纹丝不动）。

修法不是追凶手，而是让守护进程**分清「会话初始化的写入」和「用户手调」**：

1. **开机观察窗口**：`/proc/uptime < 180 s` 时进入观察期，等背光连续 6 s 不变
   （硬超时 120 s）才接管。观察期内不吸收、不记录。
2. **极限值不算偏好**：`absorb_manual()` 与 `m_set_enabled()` 都跳过 ≥99% / ≤1%。
3. **手动模式不再依赖照度**：先处理亮度，`lux` 只对自动曲线必需。
4. **调试开关 `-g`**：运行中强制进一次观察窗口，不用重启就能复现。

实测：强行写 1023 模拟开机覆盖，观察期结束后 `last_pct` 仍是 **82**（没被污染成 100）；
被抬到 1.39 的 `scale` 已重置为 1.00。

---

## 三、音频

### 3.1 输出：四颗 TFA9874

`dist/sound/` 提供功放初始化与 WirePlumber 的 **TDM 16 位**规则。上游这一项是「未实现」，
我们是可用的那一方。开机 `matepad-tfa9874.service` 上电，音量为 0 时功放自动待机。

### 3.2 采集：走 AMIC，不走 DMIC

**内置麦是模拟 MEMS 麦**，路径：

```
AMIC1/3/4/5 → MIC BIASn → wcd938x ADC1~4 → SoundWire swr2
            → TX macro 的 SWR_MIC 抽取器 → TX_CDC_DMA_TX_3
```

原厂录音时 `ADC1-4_MIXER` 全 On、`DMIC1-8_MIXER` 全 Off、`TX DMIC MUX0..7` 全 ZERO。
**别再去调 VA / DMIC。**（历史上在 DMIC 上折腾了很久，见附录 A。）

**wcd938x 的 AMIC 与 ADC 不是一一对应**：

| 关系 | 映射 |
|:--|:--|
| `ADC1` | ← AMIC1 |
| `ADC2` MUX | INP2→AMIC2 / INP3→AMIC3 |
| `ADC3` MUX | INP4→AMIC4 / INP6→AMIC6 |
| `ADC4` MUX | INP5→AMIC5 / INP7→AMIC7 |

而 `TX SMIC MUXn` 的 `ADC0..ADC3` 是 **0 起算**，指向 widget `ADC1..ADC4`。
所以「MUX1=ADC2」实际走 **ADC3 widget → AMIC4**。AMIC2 实测无信号（该焊盘没贴麦）。

**可用配置（重启后由 `alsactl` 自动恢复）**：

```
TX DEC0..3 MUX        = SWR_MIC
TX SMIC MUX0..3       = ADC0 / ADC2 / ADC3 / ADC1
TX_AIF1_CAP Mixer DEC0..3 = On
ADC1..4_MIXER Switch  = On
ADC2 MUX=INP3  ADC3 MUX=INP4  ADC4 MUX=INP5
MultiMedia1 Mixer TX_CODEC_DMA_TX_3 = On
```

| 层 | 命令 | 结果 |
|:--|:--|:--|
| ALSA | `arecord -D hw:0,0 -c4 -r48000 -d1` | 4 声道，峰值 120/130/130/137 |
| PipeWire | `wpctl status` | `61. Built-in Audio Internal Microphone`（默认源） |
| 端到端 | `pw-record --target 61` | 2 s → 3 006 464 B，峰值 402/411/422/250 |

四通道对应：ch0=AMIC1(BIAS3)、ch1=AMIC4(BIAS1)、ch2=AMIC5(BIAS1)、ch3=AMIC3(BIAS4)。
1 kHz 回环能量比：ch0 2.0–2.4k、ch1 0.4–0.9k、ch2 0.4–0.6k、ch3 0.6–0.8k，静音基线 <12。

**纪律**：

- `TX_AIFn_CAP Mixer DECx` 必须**先全关 0..7、最后只开一个**。关闭分支会无条件把
  `active_decimator` 置 -1，中途关别的 DEC 会让 DEC 永不上电。
- 动 mixer 前先 `alsactl store` 备份，`alsactl restore` 是唯一回滚手段。
- **`/tmp` 是 tmpfs，重启清空**。测试音放 `/root/tone.wav`，否则 `aplay` 报 No such file，
  录出静音，很容易误判成「麦克风又坏了」。
- **判断通不通只认「放音前后能量比」**，别用底噪 rms（安静房间 −62 dB 看起来跟坏了一样）。
- 偏压真值 `0x3022=0x50`、`0x3025=0x50`、`0x3024=0x90`，**必须在 arecord 进行中读**
  （idle 时只有 `0x3024=0x90`，空闲态读偏压没有意义）。
- 读寄存器走 regmap debugfs：`/sys/kernel/debug/regmap/<dev>/registers`
  （codec `sdw:3:0:0217:010d:00:3-wcd938x_csr`，tx macro `3220000.txmacro-tx_macro`）。
  **macro 掉电时绝不能 mmap `/dev/mem` 读它** —— 会让整机挂死重启（中招两次）。

`alsaucm` 的 `_enadev` 在本机是**静默空操作**：把 `SectionDevice."Mic"` 改名成 `MicX`
后照样返回 0 且路由一字不变，`list _devices` 恒空（官方 RB5 配置也一样空）→ 是
alsaucm 1.2.9 在此环境的问题，不是 UCM 写错。**验证 UCM 别靠 alsaucm，靠 `asound.state`。**

---

## 四、摄像头

两颗 sensor 都在跑，软 ISP 接通，能日常用。

### 4.1 链路与硬件

主线 CAMSS 走 **RDI 直通，不经过 ISP**：

```
sensor → CSIPHY → CSID → msm_vfeX_rdiY → /dev/videoN
```

| 部件 | 参数 |
|:--|:--|
| 后置 OV13B10 | CCI0 `0x36`，CSI PHY0，4 lane，MCLK0 19.2 MHz，reset gpio93，AVDD 2.8 V（gpio26），DVDD 1.2 V（gpio49，前级 gpio48） |
| 前置 Hi-846 | CCI1 `0x21`，CSI PHY2，2 lane，MCLK2 24 MHz，reset gpio78，DVDD（gpio153），AVDD 共用 gpio26 |
| 对焦 DW9714 | CCI0 `0x0c`，`pm8150l L7`，使能 gpio154 |

CAMSS 的 PHY 供电复用已有 label：`vdda-phy-supply = <&usb_l5a>`、
`vdda-pll-supply = <&wifi_l9a>`（**不要重复声明 regulator**，会撞已有节点）。

内核侧：`VIDEO_OV13B10` / `VIDEO_HI846` / `VIDEO_DW9714` / `VIDEO_QCOM_CAMSS` /
`I2C_QCOM_CCI` / `SM_CAMCC_8250` 全 `=y`。两个补丁：
`0002-media-ov13b10-of-match`（补 `of_match_table`，否则 `ovti,ov13b10` 永绑不上）、
`0003-media-hi846-matepad`（修 `set_ctrl` 返回值污染导致 `start_streaming` 立刻断电）。

**CMA 必须 256 MiB 且带 `alloc-ranges`**（`private/dby-memory-private.dtsi`）：

```dts
linux_cma: linux,cma {
	compatible = "shared-dma-pool"; reusable;
	size = <0x0 0x10000000>;                        /* 256 MiB */
	alloc-ranges = <0x0 0xc0000000 0x0 0x20000000>; /* 3.0–3.5 GiB */
	linux,cma-default;
};
```

不写 `alloc-ranges` 内核会把 CMA 放到 10.5 GiB，而 venus 的 `dma_mask` 是
`0xe0000000-1`（低 3.5 GiB）→ 硬解当场全废。加了 256 MiB 后摄像头一 buffer 13 MB ×4
才够（原来 32 MiB 报 `cma: alloc failed, req-size: 12870 pages, ret: -16`）。

抓帧示例（后置 `media0`；**`BA10` 在 VFE 格式表里没有**，SGRBG10 只映射 packed `pgAA`）：

```sh
D=/dev/media0
for e in 'ov13b10 20-0036:0' 'msm_csiphy0:0' 'msm_csiphy0:1' \
         'msm_csid0:0' 'msm_csid0:1' 'msm_vfe0_rdi0:0'; do
  media-ctl -d $D --set-v4l2 "\"${e%:*}\":${e##*:}[fmt:SGRBG10_1X10/1364x768]"
done
media-ctl -d $D -l '"msm_csiphy0":1 -> "msm_csid0":0[1]'
media-ctl -d $D -l '"msm_csid0":1 -> "msm_vfe0_rdi0":0[1]'
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1364,height=768,pixelformat=pgAA \
         --stream-mmap=4 --stream-count=3 --stream-to=/tmp/frame.raw
```

前置把 `csiphy0→csiphy2`、`csid0→csid1`、`vfe0_rdi0→vfe1_rdi0`，格式 `SGBRG10_1X10/640x480`，
抓 `/dev/video3`，四字符码 `pGAA`。

回归判据：后置 3 帧 = `3944448` 字节（3×1314816），前置 3 帧 = `1152000`（3×384000）。

### 4.2 色彩：缺的是 `hi846.yaml`，不是驱动

`uncalibrated.yaml` 里 `Ccm` 是注释掉的，实测 R/G/B = **32.6 / 36.6 / 27.7**（G 高 12%、
B 低 24%）→ 人像和墙全青绿。

**普通 3×3 CCM 治不了这个**：CCM 在 AWB 之后做色彩空间映射，而这里是 AWB 自己没收敛
（灰世界在「大片暗墙 + 一根亮管」下失效，只把 R 抬到 G 的 0.89、B 抬到 0.76 就停了）。
所以 `dist/libcamera/hi846.yaml` 用**对角阵**，等价于 AWB 之后补一次通道增益：

```yaml
- Ccm:
    ccms:
      - ct: 6500
        ccm: [ 1.05, 0.00, 0.00,
               0.00, 1.00, 0.00,
               0.00, 0.00, 1.30 ]
```

装好后日志 `Using tuning file .../hi846.yaml`，白墙变白、肤色正常。`ov13b10.yaml` 给的是
很轻的单位阵（后置本身色彩准，RAW 转出只需 R×1.52 / B×1.55）。

⚠️ 这两个数是**室内 LED 白光下凑的工程近似，不是标定值**。要准得拿色卡在 D65 下跑
libcamera 的 `ctt`。

### 4.3 翻转：归 libcamera 侧，驱动级 vflip 保留给 V4L2 直通

后置 sensor 是**倒着贴的**，而上游 DTS 的 `rotation = <90>` 只描述绕光轴 90°，
表达不了「翻过来」。

OV13B10 有硬件 vertical flip 位（`0x3821` bit4|bit5），驱动实现了
`ov13b10_set_ctrl_vflip()`，还会把 `V_WIN_OFFSET` 减 1 抵消 Bayer 相位变化
（翻转前后 AWB 增益 1.52/1.56 → 1.53/1.55，颜色不变）。

**但用户态设的 ctrl 对 libcamera 无效**：

```
$ v4l2-ctl -d /dev/v4l-subdev25 --set-ctrl vertical_flip=1
$ v4l2-ctl ... --get-ctrl vertical_flip      # 1
$ cam -c2 -C6 -s role=viewfinder,... --file=a.ppm
$ v4l2-ctl ... --get-ctrl vertical_flip      # 0  ← 被 libcamera 复位了
```

而且预设 1 与预设 0 抓出的两帧**不是镜像关系**（直接比较平均差 4.4，`flipud` 后再比
平均差 20.8）→ 说明两次都是「硬件翻转关着」的同一幅画面。

所以分两条路：

| 路径 | 做法 | 文件 |
|:--|:--|:--|
| V4L2 直通（`v4l2-ctl`、ffmpeg、脚本） | 开机设一次 ctrl | `units/matepad-cam-setup.sh` |
| libcamera（`cam`、`matepad-camera`） | 应用里 `QTransform` 软件翻 | `kubuntu-dby-w09-main/camera/matepad-camera` |

软件翻加在**图像坐标**里（`t.translate(0, ih); t.scale(1, -1)`，在
`t.translate(-iw/2, -ih/2)` 之后），与 `angle` 怎么转无关，预览和拍照都覆盖。

`matepad-camera` 不写死翻转，而是**出第一帧之后**读实际生效值：

```python
if self.probe_flip:
    self.probe_flip = False
    self.view.flip_v = not sensor_vflip_on()
```

这样将来内核/libcamera 若不再抢这个控制，应用会自动停止翻转，不会变成倒过来。

> 坑：`VIDIOC_G_CTRL` = `_IOWR('V',27,…)` = `0xc008561b`，`VIDIOC_S_CTRL` = 28 =
> `0xc008561c`，只差 1。写错成 S 的话「读」变成「把翻转设成 0」且不报错，现场表现是
> 画面突然倒过来。

### 4.4 噪点：真凶是 2.5× 数字增益 + 曝光只用了 25%

五组对照（V4L2 直通，同场景，只改曝光三件套；噪声按等亮度归一化）：

| 组 | exposure | analogue_gain | digital_gain | 亮度 R | 归一化噪声 |
|:--|--:|--:|--:|--:|--:|
| A 现状 | 792 | 1984 (15.5×) | 2560 (**2.5×**) | 118 | **14.53** |
| B 数字增益 1× | 1980 | 1984 | 1024 | 119 | 9.00 (−38%) |
| C 曝光拉满 | 3100 | 1000 | 1024 | 107 | 6.65 (−54%) |
| D 曝光满 + 低增益 | 3160 | 500 | 1024 | 86 | **4.15 (−71%)** |
| E 只靠曝光 | 3160 | 128 (1×) | 1024 | 70 | 2.04 |

物理：**数字增益信号噪声一起乘，一个光子都不会多**；模拟增益只让信号匹配 ADC 量程；
**只有曝光时间能真正收集更多光子**，SNR ∝ √t。所以全是采集端参数，没有一个算法改动。

三个改动：

1. `OV13B10_DGTL_GAIN_DEFAULT` 2560 → **1024**。这个 2.5× 是 Intel 笔记本 IPU 方案留下的
   （那边 IPA 自己管数字增益），而 libcamera simple pipeline 从不碰 `V4L2_CID_DIGITAL_GAIN`。
2. `vts_def`：预览模式 3196 → **6400**（曝光上限 3188 → 6392）；
   13 MP 两个模式（4208×3120、4160×3120）3196 → **32767**（`OV13B10_VTS_MAX`），
   曝光上限 3188 → **32759**（33 ms → 340 ms）。`vts_min` 保持原值，需要短曝光时用户态
   仍可调 `vertical_blanking` 回去。
3. libcamera IPA 的 AGC 提速（`dist/libcamera/agc-tune.patch`）。

**帧率的真相：30 fps 是假的**。4208×3120 实测 **0.4 fps**，2104×1560 实测 **13 fps**
（GPU debayer 也压不住 13 MP RAW10）。所以把 vts 拉到 6400/32767 **不损失任何实际帧率**，
却把可用曝光时间翻倍。

结果：收敛后 6392 / 15.5×，数字 1×，归一化噪声 **14.53 → 2.83（−80%）**。

前置不用改：归一化噪声只有 **0.58**（画面本来就亮，增益只用到 8×）。它「糊」是因为
Hi-846 只有 200 万像素、1632×1224 是硬件天花板。

### 4.5 对焦：镜片一直在「断电状态」

`dw9714` 好端端绑在 I2C `0x0c`，`focus_absolute` 读写都成功，CDAF 也一直在跑，
**但从来没起过作用**。固定曝光扫 14 个位置算中心区梯度能量：

```
0 8466.8   64 8451.2  128 8468.8  192 8435.7  260 8453.9  330 8455.0  400 8456.0
470 8435.1 640 8459.1 740 8434.2  850 8440.0  960 8441.9
```

整条曲线波动 0.14%，每帧均值一模一样 → **这不是「对焦不好」，是同一张图**。

三角证据：

```sh
$ grep gpio154 /sys/kernel/debug/gpio
 gpio154 : out low func0 2mA pull down      # 物理低电平
$ cat /sys/class/regulator/regulator.10/{name,state}
cam-vaf / disabled                          # VCM 供电也关着
```

这恰好是 `dw9714_power_down()` 之后的形态。而 DTS 写的是
`GPIO_ACTIVE_LOW`（从下游 Android 继承），主线驱动语义相反：

```c
dw9714_power_up()   -> gpiod_set_value_cansleep(dev->powerdown_gpio, 0);
dw9714_power_down() -> gpiod_set_value_cansleep(dev->powerdown_gpio, 1);
```

DW9714 手册的 PD 脚是「**PD=H 待机、PD=L 工作**」。于是逻辑 0（驱动以为上电）→
ACTIVE_LOW 反转 → 物理高 → 芯片待机。I2C 照样 ACK、ctrl 照样读写成功，镜片一动不动。

```diff
-	powerdown-gpios = <&tlmm 154 GPIO_ACTIVE_LOW>;
+	powerdown-gpios = <&tlmm 154 GPIO_ACTIVE_HIGH>;
```

重编 DTB 后新旧逐字节比对 `cmp -l` **只差这 1 个字节**，没有夹带别的东西。

改完两条独立方法量出同一个峰：`v4l2-ctl` RAW + 强边缘指标 → **302**（峰/谷 3.77/1.28）；
应用自己的 CDAF（粗扫 80 步 + 细扫 12 步）→ **310**。最终停在 **305**，7.7 s 收敛。

顺带修掉 CDAF 两个真 bug：

1. **曝光没稳就开始扫**：`sharpness()` 用「梯度能量 ÷ 亮度²」归一化，画面没曝起来时
   分母小得离谱。实测粗扫第一格 `lens=0` 得 0.005322，AGC 收敛后同一格只剩 0.001435
   （差 3.7 倍），把真峰完全盖住 → 旧版永远对到最暗那端。修法是等亮度连续稳定（±6%）
   满 18 帧才开始扫。
2. **翻转归属搞反**（见 4.3）。

### 4.6 开机 probe 时序：hi846 抢跑

现象：开机常整条链路起不来，`matepad-cam-setup` / `matepad-rear-cam-flip` 等满 60 s
失败，`/dev/v4l-subdev*` 一个不剩，`media-ctl -p` 里只有 csiphy/csid/vfe。

```
hi846 22-0021: i2c read error: -6
hi846 22-0021: probe with driver hi846 failed with error -5
```

`-6` = ENXIO（从设备不应答），`-5` = EIO。**不是硬件坏，是抢跑**：CAMSS / CCI /
camera regulator 都是异步 probe，hi846 赶在供电或 CCI 时钟就绪前去读 chip id，
读不到就退出，**而驱动不会自己重试**。

判据是「现在是不是已经晚了」——系统起来后手动 bind 立刻就好：

```sh
echo 22-0021 > /sys/bus/i2c/drivers/hi846/bind
# → chip id 08 46 using 2 mipi lanes
# → /dev/v4l-subdev0..25 一次性全出来
```

修法：`units/matepad-cam-rebind.sh` + `.service`（oneshot，
`Before=matepad-cam-setup.service`）。每秒检查、逐个 bind、全绑上立即退出；
30 s 还不行就 exit 1，让 cam-setup 自己去报错 —— 别让开机挂着一个假成功。

不重启也能复现：`echo 22-0021 > .../hi846/unbind` 再跑 `matepad-cam-rebind`。
（`unbind` 路径本身会在 `hi846_power_on → clk_branch_toggle` 打一条 WARN，**只有手动
unbind 才触发**；开机是「从未绑定 → bind」，不经过 remove。）

---

## 五、视频硬解（Venus）

**结论**：`h264_v4l2m2m` 真硬解，**720p 及以下可用**；1080p 卡住是固件边界，不是「没做」。

### 真凶是固件加载太早，不是 TZ 签名，也不是 SMMU

```
[0.62] qcom-venus: Direct firmware load for qcom/dby-w09/venus.mdt failed with error -2
[0.62] qcom-venus: fail to load video firmware
[0.62] qcom-venus: probe with driver qcom-venus failed with error -22
```

`-2 ENOENT` 被包装成 `-22`。**0.62 秒**是决定性时间戳：本机 initramfs 只负责挂根，
rootfs 是 `do_mounts` 阶段才挂上的，那一刻 SD 卡上的固件根本不存在。
而且 `venus_firmware_init()` 失败返回 `-ENODEV` 而非 `-EPROBE_DEFER`，**驱动直接放弃、
永不重试**（「手动 bind 能起来」就是因为 bind 发生在 rootfs 挂载之后）。

**修法**：把固件同时塞进 FIT 的 ramdisk（`dist/mk-ramdisk-fw.sh`）。改完 probe 立刻成功：

```
[0.69] qcom-venus: VenusLow : F/W version: 14:VIDEO.VPU.1.0-00096-PROD-2
```

`/dev/video14`（encoder）/ `/dev/video15`（decoder）随之出现。固件版本正好 **1.0.96**，
与 `vdec.c` 里 EOS 空 buffer 的版本分支一致（`is_fw_rev_or_older(1,0,96)` →
`device_addr = 0`）。之前把 SMMU `iova=0` fault 归咎于 EOS 也是错的，那只是 probe 失败后
残留半初始化的表现。

### 实测边界

| 场景 | 结果 |
|:--|:--|
| 320×240 H.264 | ✅ 100 ms |
| 640×480 / 1280×720 H.264 | ✅（720p 3 s 片段 398 ms） |
| 720p HEVC | ✅ |
| **1920×1080 H.264 / HEVC** | ❌ 卡在 `poll`，25 s 后被 SIGKILL |

1080p 时固件能正确协商 `sufficient resources (1920x1088)`，之后不再吐帧，dmesg 一条错误
都没有 —— 这就是固件上限。上游 README 也只写「H.264 tested」，没声称 1080p。

**状态污染特性**：一旦跑过 1080p 失败，**同一启动周期内连 720p 也会跟着失败**（固件进了
坏状态）。要重测必须先 `reboot`。

### 两个「别再动」的地方

1. **不要给 venus 去掉 mmcx**：只留 `venus/vcodec0/mx` 三个 power domain 会把 probe 提前到
   0.587 s，固件又找不到。sm8250.dtsi 原来四个域反而让 probe 落在 rootfs 之后。
2. **不要为 1080p 动 CMA**：CMA 放到 10.5 GiB 后 venus 的 `dma_mask`（低 3.5 GiB）
   映射不到，连 720p 一起废，现象同样是卡 poll、无报错。CMA 的 256 MiB 是为了摄像头，
   必须带 `alloc-ranges`（见 4.1）。

---

## 六、传感器与环境自适应

上游靠**带 CCT 补丁的 libssc** + `iio-sensor-proxy`。本机没有 libssc（Ubuntu 的
iio-sensor-proxy 不带 SSC 后端），全部由自写的 `matepad-sensord` 直读 SLPI（经 hexagonrpcd）。
`install.sh` 检测到 `matepad-sensord` 会 `mask` 掉 `iio-sensor-proxy`
（两者会抢同一个 D-Bus 名，报 `Two services allocated for the same bus name`）。

### 6.1 SEE 里到底有哪些 sensor：`"*"` 通配不管用

```
$ matepad-sensord -L              # 通配，返回空
$ SENSOR_NAME=ambient_light matepad-sensord -L
SUID: 5f5f5f534c4131303733534354736d61     # ASCII "___SLA1073SCDsma"
```

**必须按名字逐个问**，`*` 在这颗 SLPI 上返回空。

| 名字 | SUID | 结果 |
|:--|:--|:--|
| `accel` | `61ab5376…` | 有样本 |
| `ambient_light` | `5f5f5f53…` | 有样本（华为 SLA1073SC 六通道光谱） |
| `mag` | `64bba517c99049bfac450869b71d795b` | 有样本（μT） |
| `amd` | `0f9c96c9…` | 订阅成功但**从不出样本** |

`ambient_light` 样本是 4 个 float + 1 个 uint32：`[0]`=lux、`[1]`=色温 K、
`u3` 大概率是精度等级。室内 93–105 lux / 3770 K 物理上站得住。
用屏幕背光做反向验证：背光 0 与 1023 时读数只从 99 变到 101 lux → 测的是真实环境光。

### 6.2 D-Bus 接口

| 属性 | 类型 | 值 |
|:--|:--|:--|
| `HasAmbientLight` | `b` | true |
| `AmbientLightLevel` | `u` | lux |
| `AmbientLightLevelUnit` | `s` | `"lux"` |
| `AmbientLightColorTemperature` | `u` | K（非标准，给 cctd 用） |
| `HasCompass` | `b` | true |
| `CompassHeading` | `d` | 度 |
| `LightLevel` / `LightLevelUnit` | `d` / `s` | 兼容旧拼写 |

采样：无人 claim 时 2 Hz，`ClaimLight` 提到 5 Hz。变化 <5% 不 emit，避免 D-Bus 风暴。
`mag` 只在有人 `ClaimCompass()` 时才 5 Hz 开流，否则关掉省电。

### 6.3 指南针：用旋转矩阵，不用投影法

```
probe 0: -22.4296 111.432 74.9014        # |B| ≈ 136 uT
```

以 g 为单位「向上」向量，`east = H × g`、`north = g × east`，把两个基写进设备坐标，
`heading = atan2(east_y, north_y)`（0=北，顺时针，顶边朝向）。

> 为什么不能用「投影到屏幕平面再 atan2」：平板俯仰 45° 时，在 45°/135°/225°/315° 四个
> 对角位置会偏到 54.7°（差 9.7°）；用真实基向量则 0–70° 俯仰、8 个方位全部精确。

自检 `matepad-sensord -t`：用旋转矩阵构造 8 方位 × 4 俯仰共 32 个姿态，喂给**真正在跑的**
`heading_from()`（不是副本），要求误差 <0.5°。`dby-selfcheck` 会调它，符号写反会被抓到。

> 自检本身也翻过车：第一版把坐标变换写成转置（`b[k] = B[0]*xv[k] + …` 而不是 `B·axis[k]`），
> 结果全部镜像（45° 出来 315°）—— 错的不是被测函数，是测试。

**已知限制**：键盘磁体紧贴磁力计，硬铁偏移很大（|B| 136 μT，地磁约 50 μT）。可放
`/var/lib/matepad/mag-cal` 或 `MATEPAD_MAG_OFFSET="x y z"` 扣掉；扣之前朝向随转动变化是
对的、绝对值有偏。

### 6.4 自动亮度：必须自己写

```
$ strings /usr/lib/aarch64-linux-gnu/libexec/org_kde_powerdevil | grep -ci AmbientLight
0
```

一个字节都没有 —— KDE 到 Plasma 6.1 才把它加进 powerdevil。所以
`dist/sensors/matepad_autobright.c` 是必需的，不是美化：

- 对数曲线 `pct = 8.1 + 23.0·log10(lux+1)`：1 lux ≈ 15%、100 lux ≈ 54%、1000 lux ≈ 77%。
  线性映射会让室内变化看不出来、一到户外直接顶满。
- 平滑：每 200 ms 走剩余距离 6%，约 2 s 到位（LCD 上一个阶跃就是可见的闪）。
- 不抢控制权：每轮读回背光，发现自己刚写的值被别人改了（亮度键、闲置变暗、滑块），
  就退让 60 s。
- 下限 6%，自动路径永不黑屏。

实测 102 lux → 562/1023（55%），与曲线吻合。

**开关链路**（三处入口共用一条）：

```
系统设置 → 硬件 → 自动亮度        ┐
matepad-brightness on|off         ├→ org.matepad.AutoBright（系统总线）
/etc/matepad/autobright.conf      ┘        ↓
                                matepad-autobright → /sys/class/backlight
```

- 只读的 `/etc` 挡不住普通用户的 KCM，所以开关做成 D-Bus 方法 `SetEnabled(b)` /
  `SetScale(d)`，守护进程收到后自己落盘。D-Bus 策略里只有 root 能占名字，任何用户都能发消息
  —— 最坏只能改一个亮度开关，和拖滑块同级。
- 关掉时不做任何事：不写背光、不落盘、`ReleaseLight`；手动设的亮度原样保留。
- 开回来立刻重新接管（`cur = -1` 重新读实际背光，从当前位置平滑走过去）。
- 配置文件就是状态：实测关掉 → 手动设 300 → 重启服务 → 仍是 300 且 `Enabled=false`；
  打开后 4 s 回到 530。

KCM 是 90 行 QWidget 模块（`dist/sensors/kcm/`），无 QML、无 KConfigDialog，只用
`QDBusMessage` 打两个方法。编译期三个坑：

- `KCModule` 头在 **`KConfigWidgets`** 里，不在 `KCMUtils`（后者只有
  `kcmodulecontainer.h` / `kcmoduleproxy.h`）；`#include <KCModule>` 能用是因为
  `/usr/include/KF5/KCModule` 这个转发头。
- `KDEInstallDirs` 把 `MODULE` 库输出放在 **`<build>/bin/`**，不是 build 根目录。
- 平板默认 `ports.ubuntu.com` 实测只有 **83 KB/s**；换 `mirrors.aliyun.com/ubuntu-ports`
  后 1.24 MB/s。原文件备份 `/etc/apt/sources.list.d/ubuntu.sources.orig`。

想在 ssh 里看 KCM 长什么样，别抢正在跑的会话：`kcm/test/snapshot.cpp` 编一个离屏渲染器
（`-DKCM_SNAPSHOT=ON`），`QT_QPA_PLATFORM=offscreen` 直接 `grab()` 成 PNG。真在会话里看，
`spectacle` 需要 `DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus`，只给
`WAYLAND_DISPLAY` 会报「KWin 混合器不可用」。

### 6.5 环境色温：最终走 KWin 自带的 Night Color

数据链路：

```
SLA1073SC → matepad-sensord（AmbientLightColorTemperature）
  → matepad-cctd（**系统级**服务，User=桌面用户）
  → org.kde.KWin /ColorCorrect.preview(cct)
  → CRTC 的 GAMMA_LUT（硬件查表，位于扫描输出后级）
```

gamma LUT 与合成完全解耦：不累加、不占 GPU、不受 damage 与旋转影响 —— 这就是前两条路
（自编 `paintScreen` 效果、外部写 CRTC gamma）走不通的根治办法，详见附录 A。

`matepad-cctd` 行为：订阅 `PropertiesChanged`，2 s 一次重试直到读到首个样本（它常比 sensord
先起），之后每 700 ms 按剩余距离 45% 逼近，死区 60 K，每分钟兜底重发一次。KWin 名字消失/
出现时重新探测。**只有值真变了才推一次**（重复推等于把「色温预览」OSD 刷成常驻）。

实测 KWin 的 `preview()` 是**粘住**的：写进去就一直保持（连续观察 90 s
`currentTemperature` 一直 3300，没回 `targetTemperature`），不需要周期续期。

**`/var/lib/matepad/cct.conf` 是唯一真相**：

```
enabled    用户到底要不要这个功能（关掉就一直关着，绝不擅自打开）
strength   0..100（0 = 恒 6500 K，100 = 完全跟传感器）
last_cct   上次稳定白点，开机第一帧就用它
```

| 场景 | 行为 |
|:--|:--|
| 用户在系统设置关掉 Night Color | 观察到 `enabled` 真→假（立刻），记 `enabled=false`，开机不再打开 |
| 用户重新打开 | 假→真，记 `enabled=true` |
| 偏好=开、KWin=关（被 KCM 擦掉） | 视为配置丢失而非用户选择，补回 `Active=true` |
| 偏好=关 | **一个字节都不碰 kwinrc** |

命令行入口 `matepad-display`（改完 inotify 1 s 内生效）：

```sh
matepad-display                 # 开关 / 强度 / 记住的白点 / 当前白点
matepad-display off             # 立刻回 6500 K 并记住「不要」
matepad-display strength 60
```

**为什么是系统级服务**：用户级 unit 挂在 `graphical-session.target` 后面，登录后好几秒才
起来，那几秒屏幕先按 kwinrc 固定值显示、然后「啪」一下变暖，看起来像野进程乱动。改成系统级后：

1. 开机阶段（总线还不存在）先把 `last_cct` 写进 kwinrc 恒温值 → KWin 起来读的就是正确白点，
   **第一帧就不白**；
2. 总线一出现立刻连上，订阅 `NameOwnerChanged`，KWin 上线就接管；
3. 服务没窗口、没托盘、不弹通知。

实测时序：`01:38:56 Started`（用户还没登录）→ `01:38:57 白点 3968 K 写入 kwinrc` →
`01:38:59 连上会话总线` → `01:39:03 KWin 已出现`。

> unit 里的 `Environment=` **不能写 `%U`**。实测 systemd 在本机把 `%U` 展开成 `0`，
> 服务于是去连 `/run/user/0/bus`，永远 `Permission denied`。必须由安装器替换成真实 uid。

**「色温预览」OSD 的副作用**：`org.kde.kwin.ColorCorrect` 只有 `preview()` 一个写入口，
每推一次 KWin 就向 plasmashell 发 `osdService.showText("redshift-status-on", "色温预览")`。
按 250 ms 一步平滑时提示就一直挂着。三条路前两条不通（改 KWin 配置无效 ——
`NightColorManager` 只在构造时读 kwinrc；D-Bus 不能按接口拦消息）。最终在 **OSD 的 QML 层
按文本静音**（`nightcolor/patch-osd-mute.py`，幂等）：

- `OsdItem.qml`：文本等于「色温预览」/`Color Temperature Preview` 时
  `Layout.preferredWidth/Height` 归零、`opacity: 0`、`visible: false`；
- `Osd.qml`：`PlasmaCore.Dialog` 整窗 `opacity: 0`，并在 `onVisibleChanged` 里把刚被 C++ show
  出来的窗口立刻藏掉（单靠 OsdItem 归零还会留 1 px 底）。

只有文本精确匹配才静音，音量/亮度 OSD 不受影响（已用
`osdService.showText("audio-volume-high","音量 42%")` 对照）。
**dpkg 升级 `plasma-workspace`/`plasma-framework` 会覆盖 QML，重跑一次 `matepad-osd-mute`**，
`dby-selfcheck` 里有对应检查项。步进改成 700 ms/0.45 后，稳态 30 s 内只剩 1 次 `showText`
（原来 120 次）。

**两个「隐形」坑**：

1. **配置键名必须照 `.kcfg`**。`nightcolorsettings.kcfg` 里没有 `TargetTemperature` ——
   写成它会 `KConfigSkeleton` 当未知条目丢掉、一点报错都没有，`enabled` 一直是 false。
   D-Bus 上的 `targetTemperature` 是运行时值，不是配置键。
2. **`systemctl restart sddm` 不会重启 KWin**：会话外壳重建了（会话号都变了），但
   `kwin_wayland` 进程被复用（PID 和启动时间都没变），而 `NightColorManager` 只在构造时读
   kwinrc。判据 `ps -o lstart= -p $(pgrep -f "kwin_wayland --wayland-fd")`。
   **只有整机重启才真正重建 KWin。**
3. Night Color 是**插件** `qt5/plugins/kwin/plugins/libKWinNightColorPlugin.so`，
   不在 `kwin_wayland` 或 `libkwin.so` 里 —— 在前两个二进制里 `strings` 搜
   `NightColor` 全是空，误导过很久。`kcm_nightcolor` 装着，在
   系统设置 → 显示和监控 → 夜间颜色。

**两条仍然有效的操作纪律**：

- **KWin 5.27 的截图完全不含 effect**（加载官方 `invert` 后截图与不开效果逐通道一致），
  判断屏幕效果不能靠截图。
- **绝不在远程 `systemctl --user restart plasma-kwin_wayland`** —— 会把整机弄到 ARP 都不回。

---

## 七、电源、电池、充电、休眠

### 7.1 CPU 调频：缺的是一个模块

现象：`/sys/devices/system/cpu/cpu0/cpufreq` 不存在，`CONFIG_ARM_QCOM_CPUFREQ_HW=y`
看起来该有的都有。真判据在 debugfs：

```
$ cat /sys/kernel/debug/devices_deferred
18591000.cpufreq  qcom-cpufreq-hw: Failed to find icc paths
```

`qcom_cpufreq_hw_probe()` 要先拿两条 icc 路径，其中一条来自 EPSS L3
（`interconnect@18590000`），provider 在 `drivers/interconnect/qcom/osm-l3.c`，
配置是 `CONFIG_INTERCONNECT_QCOM_OSM_L3=m` —— **模块，而系统里一个模块都没装**。
provider 不存在 → `-ENODEV` → 无限期延迟探测 → **CPU 永远跑固件默认频率**。

修法：编 `icc-osm-l3.ko` 装进 `/lib/modules/$(uname -r)/extra` + `depmod` + `modprobe`。
立刻生效，三频域出来：cpu0 1804 / cpu4 2419 / cpu7 2841 MHz。

同类的还有**震动**：`CONFIG_INPUT_GPIO_VIBRA=m` 没装模块，DT 里 `vibrator` 节点本来就在。
编 `gpio-vibra.ko` 装上即注册成 `input: gpio-vibrator`（FF_RUMBLE，不是 LED）。

> 教训：**「config 是 y/m」不等于「功能能用」**。m 的模块不在
> `/lib/modules/$(uname -r)` 里就等于没编译。排查顺序永远是
> `dmesg` → `devices_deferred` → `lsmod` → `/lib/modules/.../extra`。

`modules/` 里这两个 `.ko` 是随 7.2.10 编的，**换内核必须重编**。

### 7.2 电源模式：给 ppd 编一个 qcom 驱动

Ubuntu 的 `power-profiles-daemon 0.21` 只有 `placeholder` 与 `amd_pstate`，
`powerprofilesctl` 显示 `PlatformDriver: placeholder` —— 切「节能」只改了一个字符串，
**频率一点没动**。

按上游做法编入 `qcom` 驱动（`ppd-driver-qcom.c`）：

| Profile | CPU governor | CPU 上限 | GPU min/max |
|:--|:--|:--|:--|
| performance | `performance` | 各 cluster 最高 | 587 / 587 MHz |
| balanced | `schedutil` | 各 cluster 最高 | 305 / 587 MHz |
| power-saver | `schedutil` | 最高频 60% | 305 / 400 MHz |

实测：

```
performance  policy0 gov=performance max=1804800 | policy4 2419200 | policy7 2841600 | gpu 587/587
balanced     policy0 gov=schedutil   max=1804800 | policy4 2419200 | policy7 2841600 | gpu 305/587
power-saver  policy0 gov=schedutil   max=1075200 | policy4 1382400 | policy7 1632000 | gpu 305/400
```

`1804800 × 0.6 = 1082880`，向下取档正好 1075200 —— 与上游「按 `available_frequencies`
向下取档」一致。

装法：`libgudev-1.0-dev` / `libpolkit-gobject-1-dev` / `libupower-glib-dev`，
`meson setup -Dtests=false`（测试依赖 `python3-dbusmock`，对本机无意义），产物装
`/usr/local/libexec/loa`，用 systemd drop-in 覆盖 `ExecStart`（apt 升级 ppd 不会冲掉）。
封装在 `powerprofiles/install-ppd-qcom.sh`（幂等，`--check` 只报告）。

### 7.3 充电上限：从「4.38 V 满充」改成按容量算

上游与我们的原状都是没有：`dby-chg` 只暴露只读属性，PowerDevil 报
`Charge thresholds are not supported by the kernel for this hardware`。

为此给驱动加参数（**没有新增任何写寄存器路径**）：

```
/sys/module/dby_chg/parameters/limit_pct    50..100，默认 100
```

**为什么不能只改一个常量**：满充判定是「电压 ≥ 4.38 V 且电流 < 200 mA 连续 180 s」，
但清除条件是 `full && (voltage_uv < 4.25 V || (online && offline_seen))`。
80% 时电池约 3.95 V，**远低于 4.25 V** → 下一拍就清 `full` → 「充一点→停→再充」抖动，
一天能开关几十次。

所以 `limit_pct < 100` 走独立分支：满充点用 FG 的 `capacity` 判，清除条件也换成「掉到
`limit − 3`% 才放手」。3% 迟滞在驱动里，用户态不用维持状态机；两拍（60 s）确认才停充。

用户态：

```sh
matepad-charge-limit            # 看当前上限 / 电量 / 状态
matepad-charge-limit 80         # 80% 停充，掉到 77% 再补（写 /etc/matepad/charge.conf）
matepad-charge-limit 100        # 取消限制
```

`/etc/matepad/charge.conf` 是唯一真相，`matepad-charge-limit.service`（oneshot）开机写回。
**没有这个文件就什么都不做**，保持默认 100。默认 100 时不走新分支，行为与改造前一致 ——
这是刻意的回退路径。

实机验证（等不到 80% 太慢，用「上限压到当前电量」直接打边界）：

| 操作 | debugfs `dby-chg/status` | 现象 |
|:--|:--|:--|
| 电量 75%，`limit=75` | `full=1 enable_reg=00 want_enable=0` | 电流 −3 mA，`status=Not charging` |
| 改回 `limit=80` | `full=0 enable_reg=01 want_enable=1` | 立即恢复 −90 mA |
| 全程 | `toggles_last_hour=2` | 没有反复开关 |

> **容易误判**：`dby-chg/status` 会短暂闪 `Not charging`，因为
> `dby_chg_status()` 用 `current_ua > 0` 判充电，而输入被限在 500 mA、系统负载差不多
> 吃干净，净电流在 ±40 mA 摆。**判断真实状态看 debugfs 的 `enable_reg` / `full`，
> 不要只看 sysfs 的 status 字符串。**

**图形界面**（四层，逻辑只有一份）：

| 层 | 文件 | 作用 |
|:--|:--|:--|
| 内核 | `limit_pct` | 停充判定 |
| 逻辑 | `units/matepad-charge-limit` | 校验、写 conf、写 sysfs |
| 总线 | `units/matepad-charged.c` | 读状态 + 转发 `SetLimit` |
| 代理 | `tablet/loa-tabletd` | 用户总线 → 系统总线 |
| 界面 | `tablet/kcm/tablet_kcm.cpp` | 开关 + 50..95 滑块 + 电量/状态 |

刻意选择：滑块只到 95（100% = 不限制由复选框表达，两处都能表达同一件事会让人不知道
谁生效）；拖动停手 350 ms 才下发；写入期间停轮询（否则 1.5 s 的 `refresh()` 把界面拉回旧值，
看起来像「点了没反应」）；`chargeLimit` 为 `null` 时整组灰掉并提示「不可用」，
**绝不拿默认 100 冒充「不限制」**；守护进程把脚本 stderr 塞进 D-Bus 错误，界面报错与命令行一致。

### 7.4 RTC：停在 1970 的真因是设备树缺 SDAM offset

「RTC 没有电池」的判断是错的。硬件有 RTC，`rtc-pm8xxx` 在跑，`/sys/class/rtc/rtc0` 一直存在
—— 只是读出来永远 1970 且写不进：

```
$ hwclock -w
hwclock: ioctl(RTC_SET_TIME) to /dev/rtc0 failed: No such device
```

`ENODEV` 不是权限也不是硬件故障。`rtc-pm8xxx` 把时间基准存在 PMIC 的 SDAM 里（双系统共用
同一个 RTC），驱动通过 `nvmem-cells = <&rtc_offset>` 拿 cell；没有它 `set_time` 直接 ENODEV。

需要两段设备树（`CONFIG_NVMEM_SPMI_SDAM` / `RTC_DRV_PM8XXX` / `RTC_HCTOSYS` /
`RTC_SYSTOHC` 本来就全开）：

```dts
&{/soc@0/spmi@c440000/pmic@0/rtc@6000} {
        nvmem-cells = <&rtc_offset>;
        nvmem-cell-names = "offset";
};

&{/soc@0/spmi@c440000/pmic@0} {
        nvram@b100 {
                compatible = "qcom,spmi-sdam";
                reg = <0xb100>;
                #address-cells = <1>;
                #size-cells = <1>;
                ranges = <0 0xb100 0x100>;

                rtc_offset: rtc-offset@bc { reg = <0xbc 0x4>; };
        };
};
```

补上后 `hwclock -w` 不再 ENODEV，`RTC=UTC` 完全一致。`CONFIG_RTC_HCTOSYS` 会在启动时直接用
RTC 设好系统时间，**开机第一秒就是准的**。这也消掉了「文件 mtime 来自未来」的窗口。

`matepad-hwclock` 因此降级为纯兜底：RTC 可信就一个字节不碰，只有掉电清零时才用
`/var/lib/matepad/hwclock.state` 恢复；`save` 时除了存 state 还 `hwclock -w`。

**RTC 闹钟**：上游 dts 的 `qcom,no-alarm` 让驱动跳过 `platform_get_irq()`
（`rtc-pm8xxx.c:616`），alarm_irq=0 → 没有 `wakealarm`。该属性已从 dts 删除。
**状态：已改 DTB，未刷机验证**（`rtcwake -m mem -s 60` 待测）。

### 7.5 休眠：一直是好的

```
00:03:22  kernel: PM: suspend entry (deep)
00:05:44  matepad-volkeys: resumed after 140.8 s of suspend
00:05:47  kernel: wlp1s0: associated
```

真进了 `deep`，睡 140.8 s，短按电源键唤回；唤醒后 `ath11k` 走 MHI 重新上电，**3 秒内重新
关联**，IP 不变；resume 后 `journalctl -p err` **零条目**。

**为什么会误判**：睡眠时 WiFi 断电、USB gadget 停止枚举，远程 SSH 与串口**必然全断**。
把「睡着了所以连不上」当成「休眠坏了」，是判据错误。

**绝对不要手工写 `/sys/power/state`**：用 `pm_test=devices` 会卡死在冻结阶段（它绕过
`matepad-suspend` 的 DPMS 关闭/USB 反授权/WoWLAN 准备）。验证只能走 `systemctl suspend`
或合盖。

**RTC 定时唤醒：可用（2026-11-23 17:12 实测通过）。** 旧的「不可用」结论是 SDAM offset
没补上时的误判 —— 那时 `rtc0` 连 `wakealarm` 文件都没有，`rtcwake` 自然报 `Invalid argument`。
补了 `nvmem-cells = <&rtc_offset>`（见 7.4）之后整条链就通了，实测：

```
$ rtcwake -m mem -s 60 -v
Using UTC time.
	delta   = 0
	systime = 1795425063
	rtctime = 1795425063
alarm 0, sys_time 1795425063, rtc_time 1795425063, seconds 60
rtcwake: wakeup from "mem" using /dev/rtc0 at Mon Nov 23 09:12:04 2026
suspend mode: mem; suspending system
RTCWAKE_EXIT=0
```

验收四项全中：

| 判据 | 值 |
|:--|:--|
| `suspend_stats/success` | **1**（`fail=0`，`failed_resume=0`） |
| `pm8xxx_rtc_alarm` 中断 | 2 → **3**（就是唤醒那一次） |
| 时间对账 | 睡 1795425063 → 闹钟 1795425124（+61 s）→ 醒 1795425126（**迟 2 s**） |
| `/proc/uptime` | 597 → 677 = +80 s，与 epoch 完全一致（BOOTTIME 含 suspend，时间没丢） |

**并且在 DP 镜像（`85a13139`）下测的**：醒来 `panel-iovcc/vci/vsp/vsn` 全 `1`、背光 830、
`devices_deferred` 空 —— **DP 控制器不影响 resume**，这条顺带也验掉了。

> 早前「绝对不要手工写 `/sys/power/state`」的警告仍然只针对 `pm_test=devices`
> （它绕过冻结，会卡死在 freeze 阶段）。`rtcwake -m mem` 内部就是写 `mem`，
> 这条路已实测可行，但它**不走** `systemd-suspend.service` 的 hook，
> 所以 `dby-suspend-probe` 的睡前快照/醒后自愈这次没跑。两条路都通，用途不同：
> 日常用 `systemctl suspend`（带 hook），定时唤醒用 `rtcwake`。

**观测**：`dby-suspend-probe` 挂在 `systemd-suspend.service` 的 `ExecStartPre/Post`：
睡前快照到 `/run/dby-suspend/pre`（面板/WiFi/蓝牙/声卡/ADSP/USB/RTC/内存），醒后对比落
`/var/log/dby-suspend/<时间>.log`，**并就地自愈**（WiFi 没回来重绑 ath11k、ADSP 掉了重启、
路由丢了重跑 `dby-audio-route`）。`dby-selfcheck` 的「休眠」段判据是「是否真睡够 5 秒」，
不是「有没有报错」—— 睡 0.5 秒就回来日志一样干净。

---

## 八、无线：WiFi / 蓝牙 / 磁吸键盘

### 8.1 WiFi：固件竞态，不是供电问题

`ath11k_pci` 是 **builtin，1.47 s 就 probe**，而 SD 根 fs 1.7–3.7 s 才挂载 →
`/lib/firmware` 还读不到：

```
ath11k_pci: Direct firmware load for ath11k/QCA6390/hw2.0/amss.bin failed with error -2
ath11k_pci: failed to power up mhi: -110
```

**根治 = 把 `amss.bin` / `board-2.bin` / `m3.bin` 打进 initramfs**（ramdisk 1.80 → 3.48 MB）。
改完 probe 提前到 **1.41 s 成功**、1.85 s 拿到 chip_id。

**别再往「PCIe 供电 / 芯片挂死」方向查**：`DBY: pwrctrl power on failed: -517` 只是首次
probe defer，第二次就 link up 了。

> 另一个坑：设备上 `amss.bin` 若是 **0 字节**（解压失败留下的空壳），会遮蔽正常的
> `amss.bin.zst`，表现为固件「找到了」却永远等不到 MHI ready（-110）。
> **看到 -110 先 `ls -l` 看固件是不是 0 字节。**

WLAN MAC `XX:XX:XX:xx:xx:xx`，首字节 bit1=0 → 全局唯一华为 OUI，不是本地管理地址；
跨多次重启一致 → **本来就稳定，无需处理**。上游那句「固件生成、可能每次变」是通用提醒。

### 8.2 蓝牙：原厂地址与配对迁移

原厂 MAC `XX:XX:XX:xx:xx:xx`，从鸿蒙 `/data/misc/bluedroid/bt_config.conf` 直接读出
（`adb shell su -c` 是 uid=0）。写进 DTS 小端：`[xx xx xx xx xx xx]`。
重启后 `btmgmt info` 显示该地址，`bluetoothctl show` 报 `(public)`。

同一份文件里有 7 台配对设备的 link key，用 `matepad-bt-import` 导进 BlueZ，
**5 台**（含 P-256 的 type 8）已在 `bluetoothctl devices` 里。

### 8.3 磁吸键盘 / MT5727 无线供电：**只到「能编过」**

补丁 `dby-w09-kernel-main/patches/0016`，只取 mt5727 驱动（1360 行原样，7.2.10
**编译零警告**，API 无需调整），**不带上游的 `pm8150b_battery.c`**（那个会替换电量计，
我们用自己的 `dby-fg`）。dts 加 `i2c3@0x2b` + 6 组 pinctrl。

原 `hall-probe` gpio-keys 占着 gpio121/23，已整节点撤掉让给驱动 —— **MT5727 拿不到霍尔就
完全不发射**（`if (!kb && !pen) stop`）。**副作用**：`matepad-typing-watch` 的 `SW_DOCK`
事件没了，有键盘后要改读 mt5727 sysfs。

用户态 `dist/tablet/bluetooth/`（udev 规则 + 服务 + 脚本，无硬件时 `exit 0`）。
**本机没有键盘，probe 之后的供电/回连/吸附检测一件没验。**

> **2026-11-23 更正（两条）**
> 1. 笔侧供电**已经在工作**：`/sys/bus/i2c/devices/3-002b/tx_status` 实测
>    `hall_pen: 1 / coil: pen / vin_mv: 5491 / iin_ma: 224`（`chip_id 0x5727`，`fw 0.1034`）。
> 2. 键盘的正确路径是**蓝牙 HOGP**，不是 MT5727 的 I2C-HID。MT5727 只做两件事：
>    给线圈供电、用霍尔（`hall_keyboard`）告诉用户态"有键盘吸上来了"。真正的卡点是
>    BlueZ `profiles/input/hog-lib.c: ccc_read_cb()` —— 华为键盘拒绝读 CCC，读失败后
>    BlueZ 直接 `goto remove`、不写 CCC，通知不使能，`uhid` 输入节点根本不创建。
>    9 行补丁（CoWave-Fall 的 `0001-hog-ccc-read-failure.patch`）在**本机 BlueZ 5.72** 上
>    `patch --dry-run` 通过（fuzz 1，offset 34）。详见
>    `RESEARCH-SM8250-PEER-2026-11-23.md` §2。
> 3. **`mt5727-bt-link.service` 每次开机 failed，原因不是硬件**（2026-11-23 06:35 实测）：
>    ```
>    /usr/local/libexec/mt5727-bt-link.sh: 24: /usr/bin/rfkill: not found
>    Main process exited, code=exited, status=127/n/a
>    ```
>    CoWave 的脚本装上了，但 `rfkill` 这个包没装 → 第 24 行就 `127` 退出，
>    **线圈供电那段代码从来没执行过**。同刻 MT5727 状态 `powered: 0 / tx_on: 0 /
>    hall_keyboard: 0`（笔侧 `hall_pen: 1` 正常）。修法：`apt install rfkill` 后
>    `systemctl restart mt5727-bt-link`。**在没有键盘的情况下也只能走到"通电"这一步**，
>    HOGP 那 9 行补丁仍是先决条件。

---

## 九、USB：Type-C 角色与 USB3 冷启动

三段独立的问题，历史上被混成一团，这里分开写。

### 9.1 reg 窗口越界：`DWC3_LLUCTL` 落在 0xcd00 之外

`sm8250.dtsi` 给 `usb@a600000` 声明的窗口是 `reg = <0 0x0a600000 0 0xcd00>`，而
`core.h:183`：

```c
#define DWC3_LLUCTL(n)		(0xd024 + ((n) * 0x80))
```

`0xcd00 = 52480`，`0xd024 = 53284`，**短了 0x324 字节**。越界那页从没 ioremap，
`pte = 0` → level 3 translation fault，崩在 `dwc3_core_init+0xcd8`
（`drivers/usb/dwc3/core.c:1511`）。

**三个条件必须同时满足才崩**：`maximum_speed == USB_SPEED_SUPER` +
`DWC3_IP_IS(DWC31)` + `hw_mode != GADGET`。
所以「降成 high-speed 就好了」是这个 bug 的典型伪装。

```dts
&usb_1_dwc3 {
	reg = <0 0x0a600000 0 0x10000>;   /* 原 dtsi 是 0xcd00 */
	maximum-speed = "super-speed";
	phys = <&usb_1_hsphy>, <&usb_1_qmpphy QMP_USB43DP_USB3_PHY>;
	phy-names = "usb2-phy", "usb3-phy";
};
```

安全性：`0xd024 + 3*0x80 = 0xd1a4`，0x10000 覆盖四个 USB3 端口还有大量余量；父节点
`usb@a6f8800` 的 `ranges;` 是 1:1 直通，`0xa610000` 距离 wrapper 的 `0xa6f8800`
还有 0xe8800，不会 alias。

顺带恢复：`usbdp_l18a: ldo18`（904 mV，QMP PHY 的 `vdda-phy-supply`；`vdda-pll` 复用
`wifi_l9a`=ldo9 1.2 V）、`&usb_1_qmpphy { status = "okay"; }`、SS endpoint 恢复 dtsi 原连法。

### 9.2 冷启动延迟：三个原因叠着，只有第一个是主因

| 序 | 原因 | 影响 | 修法 |
|:--|:--|:--|:--|
| ① **主因** | `CONFIG_PHY_QCOM_QMP_COMBO=m` + `CONFIG_USB_DWC3=y`，而 `/lib/modules` 在 SD 卡上 22 s 才可见（initramfs 只 1.8 MB，不带模块） | 内建 dwc3 在 11.5 s probe，`devm_phy_get("usb3-phy")` 找不到驱动 → `-EPROBE_DEFER` → 队列只在有设备新增/绑定事件时重扫 → 26 s 起或永不（最早那次 91 s + 人工插拔） | `PHY_QCOM_QMP_COMBO=y` |
| ② 次因 | dtsi 里 phy 与 dwc3 的 graph 端点互指（`phy@88e8000` port@1 ↔ `usb@a600000` port@1），加上 `phys` 属性构成 `dwc3 → phy → dwc3` 环；fw_devlink 处理环的方式是**直接丢弃排序链接**（日志 `Fixed dependency cycle(s)`） | 「supplier 先于 consumer」的保证没了 | `&usb_1_qmpphy_usb_ss_in { /delete-property/ remote-endpoint; };` |
| ③ 兜底 | 角色可能没下发（dwc3 在 typec 之后才绑上，错过那次 role 下发，停在 `device`，只有 udc 没有 xhci） | 无 xhci | `dby-usb-rescue.service` |

拆环有两个细节：**只能删 phy 这一侧**（删 dwc3 那侧会变成 `phy → dwc3`，配上 `phys`
又是环）；**端点节点本身留着**，只删 `remote-endpoint` 属性（typec mux 注册走 `port@0`）。

connector ↔ dwc3 之间还有第二个环（`dby_connector_hs` ↔ `usb_1_dwc3_hs_out`），
**故意不处理**：拆它会改变 typec 的 probe 语义，而现状（typec 后到、角色由救援单元补下发）
是验证过可用的；DWC3 不在 DT 里等 connector，不阻塞 dwc3。

**判定 `-EPROBE_DEFER` 的依据**（不是猜）：`drivers/base/core.c` 的
`__dev_probe_failed()` 只在 **非** defer 时 `dev_err`。日志里能出现
`deferred probe pending: dwc3: failed to initialize core` 这段 reason 文本，恰恰证明
`ret == -EPROBE_DEFER`（reason 就是它写进去的）。

**实测结果（03:15 重启）**：

```
[ 1.980] xhci-hcd xhci-hcd.1.auto: xHCI Host Controller
[ 1.981] xhci-hcd xhci-hcd.1.auto: Host supports USB 3.1 Enhanced SuperSpeed
[ 2.227] usb 1-1: new high-speed USB device number 2 using xhci-hcd
```

`deferred probe pending: dwc3` 一行都没有；`Fixed dependency cycle(s)` 里 phy↔dwc3 那条
消失；role 起来就是 `host`，插着的 Ubuntu 盘 2.2 s 自动挂 `sdg`。

### 9.2.1 实机验证：真 U 盘（2026-11-18 03:00）—— **OTG/host 已闭环，不要再当待办**

判断依据全部来自那次真机插拔，不是推断：

| 观测 | 值 | 说明 |
|:--|:--|:--|
| `Bus 002` root hub | `10000M`，`Host supports USB 3.1 Enhanced SuperSpeed` | SS 链路真的立起来了（PHY 双 phy + `maximum-speed = "super-speed"` 生效） |
| U 盘 | `sdg`，250 GB，`blkid` = Ubuntu 26.04.1 安装盘（iso9660 + 可写 ext4） | 枚举、分区扫描、文件系统识别全通 |
| 速率 | **480 M** | **U 盘自己的上限**：主控 Chipsbank CBM2199 是 USB 2.0 器件，不是链路降速。要证 SS 得换 3.0 盘 |
| 冷启动 | `1.980 s` xhci 注册、`2.227 s` 设备枚举 | 修 reg 窗口 + `PHY_QCOM_QMP_COMBO=y` 之后 |

**判据陷阱（实测踩过）**：`role=device` 时没有 xhci 是**正确状态**，不是故障。typec 报
`data_role = host [device]`（方括号里是当前值）说明接的是充电器/上位机，本机就该只有
`udc`、没有 host 控制器。强推 `echo host > .../role` 会造出 TCPM 与 dwc3 不一致的状态
（实测过，确实不一致）。

**与鸿蒙对照**：鸿蒙那侧的 USB 用户态只有 gadget（`vendor/etc/init/hw/init.qcom.usb.rc`
里全是 `sys.usb.config` / `mass_storage` / mtp 那一套，`persist.sys.usb.config=manufacture,adb`），
host 方向完全靠内核 dwc3 + TCPM，和我们这条路径同源；差别只在 vendor 内核用的 DTB 我们拿不到。
所以 host/OTG 这块**没有可抄的鸿蒙侧差异化实现**，我们已经对齐且更强（SS 10 G 与 DP altmode 同时可用）。

### 9.3 救援单元：安全网，不是修复

```ini
[Unit]
DefaultDependencies=no
After=systemd-journald.socket systemd-udevd.service
Before=sysinit.target
Conflicts=shutdown.target
ConditionPathExists=/sys/bus/platform/devices/a600000.usb

[Service]
Type=oneshot
RemainAfterExit=yes          # ← 缺了它开机会被拉三次

[Install]
WantedBy=sysinit.target
```

脚本逻辑（`units/dby-usb-rescue.sh`）：

1. 轮询把 `a600000.usb` 写进 `/sys/bus/platform/drivers/dwc3/bind`，最多 30 s
   —— PHY 一就绪就接上，不等固定时长；
2. 绑上后**继续等 typec 最多 20 s** 再判角色（dwc3 可能很早就自然绑好，若此刻判
   「已绑、无需对齐」退出，typec 晚到时角色就没人补了）；
3. 不符就重绑 `qcom,pmic-typec`；
4. 重绑无效再 `echo host > /sys/class/usb_role/a600000.usb-role-switch/role`
   —— **只在 typec 明确报 `[host]` 时才用**。typec 报 `[device]` 说明接的是充电器/上位机，
   没有 xhci 是**正确**状态，强推反而让 TCPM 与 dwc3 不一致。

幂等：dwc3 已绑 + typec 已 host + xhci 已在时一行不动。日常开机 0 s 判
`xhci already up` 退出，无副作用。

> `RemainAfterExit` 之前踩过：`NRestarts=0`、`Restart=no`，日志里三次
> `Started dby-usb-rescue.service` 是三个独立 start job。健康时三次都瞬间退出无害，
> **但故障状态下三个实例会并发写同一批 sysfs 互相踩**。

### 9.4 角色不同步的手工恢复

```sh
# 顺序：先让 dwc3 绑上，再重绑 typec
echo a600000.usb > /sys/bus/platform/drivers/dwc3/bind
echo c440000.spmi:pmic@2:typec@1500 > /sys/bus/platform/drivers/qcom,pmic-typec/{unbind,bind}
```

### 9.5 DP Alt Mode —— **已启用并绑定，只差一台 USB-C 显示器**

> **【标记 2026-11-23 17:05】结论已定，照抄 svesnav 方案，不再改设计。**
>
> | 项 | 状态 |
> |:--|:--|
> | 根因 | 7.2 把 msm DP 改成 DRM bridge；`&mdss_dp_out` 上的 `remote-endpoint` 把 DP 拖进一条**永不闭合**的 bridge 链（DP → PHY aux_bridge → redriver aux_bridge → connector，我们这没有 pmic_glink 收尾） |
> | 修法 | `&mdss_dp { status = "okay"; }` + `port@1` 只写 `data-lanes = <0 1>`，**不写 `remote-endpoint`**（`devm_drm_of_get_bridge` 返 `-ENODEV`，非 eDP 被宽容放行） |
> | stage1 `4fd2d1f8` | 只开 DP 控制器 → 内屏 1/1/1/1、deferred 空、DP = `msm-dp-display` ✅ |
> | stage2 `85a13139` | 加回 typec 栈 → TCPM `qcom,pmic-typec`、redriver `nb7vpq904m`、FSA4480 `fsa4480` 全绑上，`card1-DP-1` 注册 ✅ |
> | **未验** | **插 USB-C→HDMI/DP 转接器实测出图**（当前无硬件，用户明确「暂时试不了」） |
> | 已知待办 | `data-lanes not defined, set to default` 仍需观察接屏后是否正常协商；作者承认有 EDID 检测竞态，靠 `matepad-dp-recover` 重进 altmode 兜 |
> | 回退锚点 | `/root/dby-w09-kubuntu.itb.good-86d9bc3a`（无 DP 完美版）、`...st1-4fd2d1f8`（只开控制器） |
>
> 完整因果链与实测日志：`RESEARCH-DP-UPSTREAM-SVESNAV-2026-11-23.md`
> （§8 = stage1，§9 = stage2）。**音频（DP 侧 HDMI 音频 dai-link）仍未启用，按计划最后单独上。**
>
> 下面是历史过程，保留供防重犯，但**现行做法只看上面这个块**。

三块都已做：

1. `dts/dby-w09-usbdp.dtsi`：QMP combo PHY 供 0.9 V `usbdp_l18a` + 1.2 V `wifi_l9a`、
   NB7VPQ904M redriver@0x1c、FSA4480@0x43、DP altmode vdo `0x1c46`、`mdss_dp` 两 lane；
2. 内核补丁 `0017`：`0x000102b5/0x000102b6` 选 DP0/SST0、DP codec 先 prepare、
   `hw_free` 提前停 AFE；
3. 用户态：`matepad-dp-recover`（enabled+active）、`matepad-hdmi-audio-linux70`、
   `60-matepad-ddc.rules`、docked rotation。`CONFIG_DRM_MSM_DP=y` 本就开着。

**`dby-w09-usbdp.dtsi` 目前仍不 include**：里面的崩溃归因已作废（真因是 9.1 的 reg 窗口），
但 DP 那半要 NB7VPQ904M + FSA4480 真机才能验，单独一步做。

> **2026-11-23 06:36 实测（证实该 dtsi 没进树）**：`/sys/class/drm/` 只有
> `card1-DSI-1` 与 `card1-Writeback-1`，**没有任何 `card*-DP-*`**；
> `/sys/class/typec/port0-partner/` 读出来是 `accessory_mode=none`、
> `type=not_dfp`、`supports_usb_power_delivery=no`。
> `matepad-dp-recover.service` 虽 `active (running)`，但它 glob 的 `card*-DP-*` 恒为空
> ⇒ **纯空转，没在修任何东西**。所以「DP 代码齐了」只对 svesnav 的 7.0 成立，
> 本机 7.2.10 上这块是**彻底没启用**，不是「等硬件」。
>
> **2026-11-23 07:03 首次上机（FIT `767c5756`）：黑屏，已回退。**
> 不是没启动 —— sddm 和 plasma 都起来了（mesa/plasmashell cache 有写入），
> 是**面板电源被自己关了**：
> ```
> 07:03:49 aux_bridge.aux_bridge.0: deferred probe pending: failed to acquire drm_bridge
> 07:04:06 panel-iovcc: disabling / panel-vsp: disabling / panel-vsn: disabling
> ```
> aux_bridge（来自 nb7vpq904m/fsa4480 的 `orientation-switch`）永久 deferred，
> 拖住 DSI/panel probe；20 秒后 regulator late-cleanup 判定面板三路电源无人持有，直接关掉。
> **同时把音频整张声卡打掉**：
> `snd-sm8250: DisplayPort Playback: codec dai not found` → `sound card 0 not present`
> → `dby-late-bringup` status=1。typec 永久 deferred 还连带 charger probe 不了。
>
> 教训写死在 `RESEARCH-DP-BLACKSCREEN-2026-11-23.md`：
> **DTB 静态编译全过、节点结构全对，也照样能让整机不可用；没有转接头之前不要再上机。**
> 顺带：`dby-boot-marker` 把这一版标成了 `good`（它只看「没崩」），已手工改 `bad`。
> 回退：`/dby-w09-kubuntu.itb` = `86d9bc3a`，坏的留档
> `/root/dby-w09-kubuntu.itb.DP-BLACKSCREEN-767c5756`。

### 9.6 MTP：插上电脑传文件 —— 2026-11-24 02:53 实机通

**之前的真相**：initramfs 建的 gadget `/sys/kernel/config/usb_gadget/dby` 里
只有一个功能 `acm.usb0`（USB 串口控制台，`serial-getty@ttyGS0` 一直开着），
所以插到电脑上只出现一个 `/dev/ttyACM0`。平板上 **没有任何 MTP 实现**
（`which umtprd mtp-responder jmtpfs` 全空）——「传输文件」这件事从来没做过。

注意这和 §9 的 OTG 是两个方向：**OTG 是我们当主机读 U 盘**（11-18 已验），
**MTP 是我们当从设备让电脑读写我们的文件**。

**做法**：不重编内核也够 —— `.config` 里 `CONFIG_USB_CONFIGFS_F_FS=y` 一直在，
所以往现有 gadget 加一个 `ffs.mtp` 函数 + FunctionFS + uMTP-Responder（GPL-3.0，
`userspace/mtp/`）。

**顺序不能错**（错了主机枚举出一个没有接口的空设备）：

```
mkdir functions/ffs.mtp → mount -t functionfs mtp /dev/ffs-mtp
  → umtprd 打开 ep0 写描述符 → 最后 echo a600000.usb > UDC
```

**两个坑（都实测过）**：

| 坑 | 现象 | 修 |
|:--|:--|:--|
| umtprd 以普通用户启动 | `set_storage_giduid()` 的 `setegid` EPERM → `GET_OBJECT_HANDLES: FOLDER ACCESS ERROR`，电脑上目录打不开 | 以 root 运行；文件属主由 `default_uid/gid=1000` 决定，落盘仍是 `reykawn:reykawn` |
| `storage` 只写 `"rw"` | 内部 uid/gid = -1 → 同一个 FOLDER ACCESS ERROR | 写成 `"rw,uid=1000,gid=1000"` |

**验证（电脑就是那台 Ubuntu 构建机，USB `1d6b:0104`）**：

```
1-2:1.2  class=06 sub=01 proto=01           ← Still Image / MTP-PTP
gio mount -l → mtp://Huawei_DBY-W09_Linux_7.0_DBYW09LINUX70/
gio copy /tmp/x.txt …/内部存储/   → 平板落盘 -rw-r--r-- reykawn reykawn
gio copy …/内部存储/x.txt /tmp/y → 回传 diff 一致
```

隐藏项默认不给电脑看（`show_hidden_files 0`），和手机「传输文件」一致。
`acm.usb0` 保留，串口控制台照旧可用。

**开机自动拉起已验（2026-11-24 02:57:54 重启）**：服务 `enabled`，
开机后 7 s 内 `dby-mtp` 就打出 `UDC bound to a600000.usb`，电脑侧同一根线
重新枚举出 `1-2:1.1 class=0a`（CDC data）+ `1-2:1.2 class=06`（MTP），
`/dev/ttyACM0` 和 MTP 同时存在；`gio list` 正常、双向 `gio copy` 后 `diff` 一致。
脚本里那段「等 gadget 最多 20 s」是必要的 —— initramfs 建 gadget 与
`dby-mtp.service` 是并行起的，谁先谁后没有保证。

---

## 十、内部存储与鸿蒙数据

### 10.1 为什么文件管理器里一堆设备

内部存储是**高通 UFS 的 6 个 LUN，每个 LUN 各带一套 GPT**：

```
sda 117.1G ─ 40 个分区     sdb 8M   sdc 8M   sdd 32M   sde 2G   sdf 32M
mmcblk0 476.7G ─ SD 卡（我们的 /）
```

`udisks2` 把它们当成**一块盘**（model 统一 `WDC SDINFDO4-128G`，六个设备名）。
但 `grep /dev/sd /proc/mounts` **是空的** —— 对每个分区都是 `HintSystem=true` +
`HintAuto=false`，udisks 只列出、绝不自动挂载。**「一堆挂载设备」是列表，不是挂载。**

这是 UFS 驱动完全正常的证据（鸿蒙/安卓会故意藏，Linux 不藏）。

隐藏（只影响 udisks，`mount`/`lsblk` 照常）：

```udev
# /etc/udev/rules.d/90-dby-hide-internal-ufs.rules
ACTION=="add|change", SUBSYSTEM=="block", ENV{ID_MODEL}=="SDINFDO4-128G", ENV{UDISKS_IGNORE}="1"
```

用 `ID_MODEL` 而不是 `KERNELS=="sd[a-f]"`：设备名插拔 U 盘会漂移，model 不会。

| | 隐藏前 | 隐藏后 |
|:--|:--|:--|
| `udisksctl info -b /dev/sda40` → HintIgnore | false | **true** |
| `udisksctl info -b /dev/mmcblk0` → HintIgnore | false | false（SD 卡保留） |
| `lsblk /dev/sda` | 41 行 | **41 行**（内核层不受影响） |

撤销：删文件 + `udevadm control --reload && udevadm trigger --subsystem-match=block`。

### 10.2 各分区能挂出什么

| 分区 | 大小 | 内容 | 结果 |
|:--|:--|:--|:--|
| `sda38` | 576 M | `cust/` `etc/` `special_cust/` | erofs **ro 挂载成功，文件名正常** |
| `sda39` | 1.4 G | `app/`（8 个预装 Pad 应用）+ `DBY-W09/all` | erofs ro 同上 |
| `sda40` | 106.7 G | **鸿蒙 `/data`**（f2fs） | 见 10.3，需内核补丁 |
| `sda37` | 7.2 G | PARTLABEL = `super` | **不是文件系统**，Android 动态分区容器，要 `lpunpack` 拆 |
| `sda30/35/36` | — | erofs 系统分区 | ro 可挂 |

`sda39/app/` 下是**标准 APK**，可直接拷：

```
BiliBiliHD_Pad.apk  Douyin_Pad.apk  KuaiShou_Pad.apk  WPS_Pad.apk
Xiaohongshu_Pad.apk  CAD_Pad.apk  NewSkyerDraw_Pad.apk  DayDayToBusiness_Pad.apk
```

### 10.3 f2fs `/data`：三道关，最后一道差点判错

挂 `/data` 不是一道关。每道关的结论都靠**直接读盘**钉死，不是推断。

**第一道 —— `large_nat_bitmap` 老布局**

```
F2FS-fs (sda40): using deprecated layout of large_nat_bitmap, ..., chksum_offset: 4092
F2FS-fs (sda40): Failed to get valid F2FS checkpoint
```

`sanity_check_ckpt()` 里这条 warn 后面紧跟 `return 1`，是判决不是提示。数据本身没问题：
手算 block 512 的 crc（`~zlib.crc32(data, seed ^ 0xffffffff)`）= `0xf3fb8554`，
与块尾 4092 处存的字逐位相同。

补丁（`apply-72.py` 第 4 项）：只接受 `checksum_offset == 4092` 这一种已知偏移，
其它值仍按损坏拒绝，并且**只在只读时放行**。

**第二道 —— summary journal 里的内容读不出来（不是"位置错"）**

放行 checkpoint 后立刻撞上：

```
F2FS-fs (sda40): accepting legacy large_nat_bitmap layout (chksum @ 4092)
F2FS-fs (sda40): invalid journal entries nats 349 sits 58
```

这条我一度判错成"厂商按 16 KB 页排 journal，位置整体错位"。**那个结论是错的**，
被我自己的三个实测否掉：

| 实测 | 结果 | 含义 |
|:--|:--|:--|
| 在 summary 块里暴力扫"连续合法 7 字节 summary 串" | 最长串从 **1014** 开始，439 条，正好在 4091 处断 | `1014 = 2 × 507`，`sum_journal_size` 就是主线的 507，**位置没偏** |
| 拿磁盘 NAT 表反查 journal 里那 6 条"条目" | **6 条没一条对得上** | 13 字节那条路是巧合，journal 内容不是主线格式 |
| 用 checkpoint 的 `cur_data_blkoff` 算 `data_sum_blocks` | 309+171+47 = 527 条 → `npages_for_summary_flush` 返回 2 | `cp_pack_total_block_count = 2 + 2 = 4`，与盘上完全一致 |

所以：**summary 区布局与主线一致，只有 journal 段的内容解释不了**。
`fsck.f2fs` 1.16 撞的是同一堵墙（`truncate n_sits(58) to SIT_JOURNAL_ENTRIES(6)`），
它是靠截断硬咽下去，也不是真读懂了。

补丁（第 5 项）只读时把两个 journal 清零后继续；rw 仍 `-EINVAL`。

**第三道 —— 丢了 journal，SIT 计数自检必然不过**

```
F2FS-fs (sda40): SIT is corrupted node# 447393 vs 447056
F2FS-fs (sda40): Failed to initialize F2FS segment manager (-117)
```

差 337。这正是丢 journal 的代价：SIT journal 记的段有效性一起没了。
这一层和后面 `sanity_check_curseg()`（拿 `next_blkoff` 对 SIT bitmap）都是**纯分配记账**，
只读读文件根本不看：查 inode 走 NAT 表，读数据块用 block 地址，都不碰有效块计数。

补丁（第 6~8 项）：只读 + 厂商布局时，两处计数不一致改成 warn 继续，
`curseg` 自检整段跳过。判据是 `dby_vendor_ckpt_layout()`：

```c
static bool dby_vendor_ckpt_layout(struct f2fs_sb_info *sbi)
{
	struct f2fs_checkpoint *ckpt = F2FS_CKPT(sbi);
	return __is_set_ckpt_flags(ckpt, CP_LARGE_NAT_BITMAP_FLAG) &&
		le32_to_cpu(ckpt->checksum_offset) == CP_CHKSUM_OFFSET;
}
```

**实测结果**（镜像 `c11c1011`）：

```
[ 117.459] accepting legacy large_nat_bitmap layout (chksum @ 4092)
[ 117.492] vendor summary journal layout (nats 349 sits 58), ignoring it for read-only mount
[ 117.530] SIT is corrupted node# 447393 vs 447056
[ 117.530] vendor layout: SIT node count differs by 337, continuing read-only
[ 117.540] vendor layout: skipping curseg sanity check for read-only mount
[ 117.544] quota file may be corrupted, skip loading it
[ 117.544] Mounted with checkpoint version = 7d3a2ccb
```

`mount -o ro` 返回 0，`findmnt` 看到 f2fs ro。**挂上了。**

**为什么读写必须拒绝**：`do_checkpoint()` 会把 `curseg->journal` 那 507 字节
序列化回磁盘 —— 而那正是我们读不出来的字节。写一次，NAT/SIT journal 就被覆盖，
厂商内核也读不回来了。所以在 `sanity_check_ckpt()` 里对非只读直接拒。

> 这里有一条自己踩过的坑值得记下：调试中我一度以为"块 512 不是 checkpoint、
> 内核结构与主线不同"，因为按经典 `struct f2fs_checkpoint` 偏移解析出来全是垃圾。
> 真因是**这棵树的 `MAX_ACTIVE_LOGS=16`、NODE/DATA 各 8**，`ckpt_flags` 因此落在
> +132 而不是 +72。结构偏移算错，会把一切结论带偏。

### 10.4 鸿蒙 `/data` **是加密的**（这条推翻了我上一轮的"没加密"）

上一版这里写着"`/data` 压根没加密，之前的 FBE 推断是错的"。**那个结论也是错的**，
而且错得有点丢人：我只查了 `/data` 根目录（`ino=3`，确实没有 `FS_ENCRYPT_FL`）
和 `/data/media`（`ino=225`，`i_flags=0x1000` 是 `FS_INDEX_FL` 不是加密位），
就下了全局结论。真正装用户文件的是 **`/data/media/0`**，它压根没查。

挂上之后一眼就看到真相：

```
$ ls /mnt/harmony
adb  anr  apex  app  app_acc  app-asec  app-ephemeral  app-lib  app-private
app-staging  backup  bootchart  cache  cota  crypt_sd  cust  custom  dalvik-cache
data  deviceidsrv  drm  fonts  hotpatch  ...  media  ...  user  user_de  vendor  ...

$ ls /mnt/harmony/media/0 | head -3
0qP5DgAAAADOu81SeZh_gDlOFliui3Gm
0SUuiQAAAAAlXQ-wvYr7Dxj9aPZ4Ff2I
1MMBBAAAAACo7248rREBr7cBJ11jZIaQ
```

**顶层目录名是明文**（所以 `ls /mnt/harmony` 读得出来），
但**进去就全是 fscrypt 密文名**（32 字符 Base64）。抽查结果：

| 目录 | 看到的东西 |
|:--|:--|
| `media/0` | 密文名，43 项，7.6 GB |
| `app` / `app-private` / `cache` / `misc` / `system` / `drm` / `sadata` | 全部密文名 |
| `service` | `el0` `el1` —— 明文 |
| `log` | `audiofwklog` `bbox` `bt` —— 明文 |

结论：**鸿蒙的 /data 是 FBE（文件级加密），只有少数系统目录是明文**。
`superblock features = encrypt` 那句其实是真话，我上一轮把它解释错了。

**能不能解**：不能，至少不靠"取消锁屏密码"。

- 密钥在 TEE（HUKS）里派生，磁盘上没有明文副本；
- TWRP 官方对华为机型的原话就是 `Data cannot be decrypted in TWRP at this time`，
  且加密支持是 per-device 的，必须带对应厂商 keymaster blob；
- "取消锁屏密码"只让 CE 退化成默认密钥，磁盘上仍是密文；
- 真想变明文只有 `format data`（数据全丢）。

**所以用户文件（照片、文档）怎么拿出来**：回鸿蒙用 **MTP 拷**或 `adb pull`，
或者鸿蒙里 `tar` 到 U 盘。这条不丢人——`/mnt/harmony` 里能读的部分是系统侧，
用户数据本来就不该指望绕过 FBE。

### 10.5 给用户的入口

| 东西 | 说明 |
|:--|:--|
| `/etc/systemd/system/dby-harmony-mount.service` | 开机把 sda40 **只读**挂到 `/mnt/harmony` |
| `dby-data`（`/usr/local/sbin/`） | `status` / `ro` / `off` / `backup` |
| `dby-data backup` | 把 checkpoint 段（block 512 起 2 MiB）备份到 `/var/backups/harmony/` |
| `dby-data rw` | **不支持**，打印原因后退出 1；内核那层也会拒 |
| 设备路径 | `/dev/disk/by-uuid/c2162c07-f2bd-4fad-8327-7690c05d3442` |

**为什么不用 `.mount` 单元**：`.mount` 的 `What=` 是 `by-uuid` 路径时，systemd 会给
`dev-disk-by-uuid-*.device` 加**隐式 Requires**。内部 UFS 由 SCSI 异步探测，
开机 `multi-user.target` 那一刻设备单元还不存在 → 直接 `dependency failed`
（连撞两次：04:29 和 05:20）。改成 oneshot service，由 `dby-data ro` 自己轮询
最多 90 秒等设备，问题消失。

**回退镜像链（SD 卡上都在）**：

| 文件 | 内容 |
|:--|:--|
| `/dby-w09-kubuntu.itb` | 当前：`c11c1011…`（三道关全过，/data 可只读挂） |
| `.f2fs-sit` | `1aaaf474…`（只放了 journal，卡在 SIT 计数） |
| `.f2fs-journal` | `c6dadf4f…`（只放了 checkpoint，卡在 journal） |
| `.f2fs-nolayout` | `8e72191f…`（f2fs 只读放行 checkpoint，journal 未处理） |
| `.usb-clean` | `48ea5ee0…`（无 f2fs 补丁，USB 已修好） |
| `.nocycle-phy-module` | 环已拆、PHY 仍为模块（26 s 可用） |
| `.usb3-with-cycle` | 含 fw_devlink 环 |
| `.hs-only` | high-speed 降级版（USB2 only） |

### 10.6 Waydroid：门槛已清，是独立项目

**先纠正事实**：这台机器是 **Ubuntu 24.04.5 (noble)**，不是 26.04 —— 26.04.1 是插着的
安装盘。

| 要求 | 本机状态 |
|:--|:--|
| `CONFIG_RT_GROUP_SCHED=n`（postmarketOS wiki 要求**必须**禁用） | `# ... is not set` ✓ 本来就符合 |
| binder / binderfs | 本次开启 ✓（`ANDROID_BINDER_IPC=y` / `ANDROID_BINDERFS=y`） |
| `CONFIG_VETH` | `=m` ✓ |
| cgroups v2（MEMCG/SCHED/FREEZER/DEVICE/BPF） | 全 y ✓ |
| Wayland 会话（X11 不支持） | `XDG_SESSION_TYPE=wayland` + `kwin_wayland` ✓ |
| 发行版仓库 | noble **在官方第三方 repo 支持列表内** ✓ |

arm64 上是 **LXC 容器 + 原生 arm64 Android 镜像**（不是模拟），SD865 跑 Java/Kotlin 类
应用基本等于真机，重原生库的游戏看运气。**HAP 跑不了**（无 ArkTS 运行时）。

`androidboot.hardware=waydroid` 与 `waydroid-container` 单元都是装包时自动配的，
不需要改 `extlinux.conf`。**装它要加 `repo.waydro.id`、下 ~1 GB 镜像、与 docker
的 iptables 共存**——是一个独立项目，不在本次范围。

---

## 十一、交付层（`dist/`）

### 11.1 三条安装路径，各管一段

| 路径 | 命令 | 解决什么 |
|:--|:--|:--|
| 固件提取 | `sudo ./dby-bootstrap.sh install` | 从 modem 分区取 61 个厂商固件，逐个 md5 校验 |
| 全量安装 | `sudo ./install.sh` | 装全部定制文件、现编 KCM/volkeys、启用服务 |
| 一键收敛 | `sh dby-setup.run` | 换一台机器/系统跑偏，一条命令修回（1.2 MB 自解压，141 文件） |

**`dby-setup.run` 是唯一需要给别人的文件**。幂等（`cmp` 比对，相同不写）、可退
（`--undo <时间戳>`，被覆盖文件存 `/var/lib/dby/backup/`）、不越权（内核/DTB 只报不修）。

常用开关：

```sh
dby-setup --dry-run       # 只报告会改什么
dby-setup --no-sound      # 自检不打开功放（深夜/会议建议加）
dby-setup --restore-only  # 只恢复 ALSA 路由存档与 UCM
dby-setup --undo <时间戳>
```

### 11.2 固件：发配方，不发成品

内核 Image、DTB、驱动补丁、systemd unit 全是自由软件（GPL 还要求分发）。
但有一小撮不是：`adsp` / `slpi` / `venus` / `a650_zap` 是随设备授权的高通/华为签名二进制，
从这台机器的 modem 分区读出来，属于这份硬件个体。把它们打进镜像分发，别人拿到的是一份
来源不明、无法追溯的固件。所以**发配方，不发成品**（同 LineageOS 的 `extract-files.sh`）。

| 类别 | 内容 |
|:--|:--|
| 可分发（`linux-firmware` 自带） | `ath11k/QCA6390/hw2.0/{amss,m3,board-2}.bin`、`qca/htbtfw20.tlv`+`htnv20.bin`、`qcom/a650_{sqe,gmu}.fw` |
| 必须提取（`firmware-manifest.tsv` 61 个 / 约 23 MB） | `adsp.b00–b18`+`mdt`（20）、`slpi.b00–b20`+`mdt`（22）、`venus.*`（13）、`a650_zap.*`（6） |

源头是 `modem` 分区（**vfat**，ro 挂即可）：

```
/dev/disk/by-partlabel/modem
└── image/             418 个文件：adsp.*、slpi.*、venus.*、*.jsn
    └── qca6390/       amss20.bin、bdwlan.e01-e0b
```

> 别被 `/vendor/firmware_mnt/image/` 误导：转换过的机器上那里只剩 5 个 `*r.jsn`，
> 是早期残缺副本。真源头是分区本身。

**`a650_zap` 是唯一需要人工介入的**：它不在 modem 分区，DTS 写死了 OEM 文件名
`qcom/sm8250/huawei/dby-w09/a650_zap.elf`。上游 `linux-firmware` 里有
`qcom/sm8250/a650_zap.mbn`，大小完全一样（13964 B）但 md5 不同：

- 上游 `22d41ed3f78026773951988f04d34205`
- OEM `69727537d7c112b83b67d0f6aa7c5d0b`

zap shader 由 TrustZone 加载，签名必须来自 OEM，所以按 OEM 版处理。没擦除 Android 的
机器上它在 `super` 分区的 vendor 逻辑分区里（`lpunpack` 解出来后
`--from /path/to/vendor/firmware`）。缺它不会起不来，但 GPU 可能初始化失败。
上游版能否替代是**待验证假设**，不是结论。

### 11.3 目录结构

```
dist/
├── install.sh                 主安装器（幂等，--dry-run / --clean-legacy）
├── dby-setup.run              自解压收敛包
├── mk-bundle.sh               刷新 bundle/ 并重新打包（--refresh 会从设备抓快照）
├── dby-bootstrap.sh           固件提取
├── deploy.sh                  编 FIT 并写入 SD 卡（--no-reboot）
├── mk-ramdisk-fw.sh           把 venus/wifi 固件塞进 FIT ramdisk
├── units/                     全部 dby-* 单元与脚本 + dby-selfcheck.sh
│   ├── dby-data               鸿蒙 /data 的 ro / off / backup
│   ├── mnt-harmony.mount      开机只读挂 /mnt/harmony
│   ├── dby-usb-rescue.{sh,service}
│   ├── dby-suspend-probe.sh   systemd-suspend 前后快照 + 自愈
│   ├── dby-rollback.sh        FIT 快照库（--to / --auto）
│   ├── dby-boot-marker.{sh,service}   开 90 s 后标 good
│   ├── dby-safe-mode.sh       extlinux APPEND 切 multi-user
│   ├── dby-repair.{sh,service,timer}  收敛式修复（手动跑，timer 可选）
│   └── matepad-cam-rebind / matepad-cam-setup / matepad-hwclock /
│       matepad-wait-activity-manager / plasmashell-wait.conf
├── bundle/                    etc / usr / var 快照（install.sh 与 .run 的数据源）
├── modules/                   icc-osm-l3.ko、gpio-vibra.ko、gpi.ko(可选)
├── patches/                   apply-72.py（内核补丁总脚本）+ 0002/0003/0004/0006
├── sound/                     四喇叭功放 + WirePlumber TDM 16 位规则
├── volkeys/                   matepad_volkeys.c（含电源键 2.5/7 s 与组合键）
├── pen/                       matepad-pen.py（坐标 + 压力 + 掌拒 + 橡皮）
├── apps/                      matepad-camera（含 CDAF）、matepad-focus
├── sensors/                   matepad_sensord.c（accel/light/mag）、matepad_autobright.c、
│                              matepad-brightness、kcm/
├── libcamera/                 hi846.yaml、ov13b10.yaml、agc-tune.patch
├── tablet/                    loa-tabletd、loa-tabletctl、kcm/、bluetooth/
├── powerprofiles/             install-ppd-qcom.sh + ppd qcom 驱动
├── nightcolor/                matepad-cctd、matepad-display、patch-osd-mute.py
├── kwin/ambientcolor/         【已废弃】自编 KWin 效果，见其 DEPRECATED.md
├── firmware-manifest.tsv      61 个固件的字节数 + md5
├── raw2png.py                 RAW10 → PNG（最小软 ISP，调试用）
└── analyze-noise.py / noise-test.sh / cam-check.sh   相机实测脚本
```

### 11.4 自检

`/usr/local/sbin/dby-selfcheck`，最近一次结果 **61 通过 / 0 失败 / 1 警告**
（唯一警告是「还没有休眠记录」，探针装上后没睡过，属于预期空值）。

它覆盖：CPU 调频、震动、传感器（含指南针 32 姿态自检）、平板设置、休眠（是否真睡够 5 s）、
充电上限（内核有没有 `limit_pct`）、`matepad-charged` 是否在跑、OSD 静音补丁是否被
dpkg 覆盖回去、`dby-repaired-once` 是否留档。

**取证优先级**：`journalctl -k -b 0` > `dmesg`。dmesg 环形缓冲开机几分钟后就滚掉，
用它会误报「功能没起来」（ESD 那次就是）。

---

## 十二、构建与部署

### 12.1 内核

```sh
make -C /home/<user>/src/k72/linux-7.2.10 O=/home/<user>/src/k72/build \
     ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION= -j$(nproc) Image
```

四个必须项，缺一个就出事：

| 项 | 原因 |
|:--|:--|
| **绝对 `O=`** | `make -C <src> O=build` 的 `O=` 是**相对 `-C` 目录**解析的，会在源码树里建 `src/build`，用来源不明的 config 编出 41 MB 假 Image |
| **`ARCH=arm64`** | `olddefconfig` 不带它，kbuild 按宿主 arch 重新生成 → 整份 `.config` 变 **x86**（9419 行），原 4976 行全丢，`.config.old` 也被冲掉 |
| **`LOCALVERSION=`** | 否则 vermagic 带 `+`，与设备 `/lib/modules` 对不上 |
| **非沙箱** | kbuild 删自己的 `.tmp_*` 会被 safe-delete 钩子拦（`Makefile:705 错误 1`） |

**配置被搞坏的恢复源是设备 `/proc/config.gz`**（`CONFIG_IKCONFIG_PROC=y`，运行中内核的
精确配置），比任何本地备份都准：

```sh
ssh root@设备 'cat /proc/config.gz' | gzip -dc > .config
make -C <src> O=<build> ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION= olddefconfig
```

**`rebuild.sh` 会重新解包源码、冲掉改动 —— 不要跑。**

**`make Image` 会静悄悄什么都不干**（`CC` 不打印、`.o` 不生成），单目标
`make drivers/media/i2c/ov13b10.o` 同样无效。必须先 `make clean` 再全量编。
前面几次「编了但没生效」都是这个原因。

### 12.2 铁律：内核和模块必须同源部署

**只换 Image 不换 `/lib/modules` = 随机炸内核，vermagic 一模一样也照样炸。**

- vermagic 只有 `版本 SMP preempt mod_unload aarch64`，**不含结构体布局**。改过 `.config`
  后 `struct net_device` 等偏移就变了，旧 `.ko` 加载成功但一执行就读垃圾指针。
- 实际后果链：`dockerd` 建 docker0 → `br_dev_newlink` → `register_netdevice` 调
  `dev->priv_destructor`（读到 `0x100000000`）→ Oops → **Oops 时正持有 `rtnl_lock`**，
  锁永不释放 → `ip`/`/proc/net/dev`/NetworkManager 全 D 状态杀不掉 → 看起来像
  「WiFi 起不来 + 系统卡死 + 负载 15」。
- 正确流程：`make ... modules_install INSTALL_MOD_PATH=/tmp/modstage INSTALL_MOD_STRIP=1`
  → 打包 scp → 替换 `/lib/modules/$(uname -r)` → `depmod -a` → 重启。

> **本机当前是「混装态」（2026-11-23 06:35 实测，是笔技术债）**
>
> ```
> dpkg -l linux-image-dby-w09        → 7.0.14-7      ← svesnav 的包，apt 认为这是"装好的内核"
> uname -r                           → 7.2.10        ← 实际在跑，手工部署，apt 完全不知道
> /lib/modules/                      → 7.0.14-dby-w09/  7.2.10/  7.2.10.old-1900/
> /boot/                             → 只有 extlinux/ 和 grub/，没有 vmlinuz/initrd
> ```
>
> 含义有三条：
> 1. **引导走 extlinux + FIT，不是 grub** —— `/boot` 里没有内核文件，改内核等于重打 `.itb`；
> 2. **`apt upgrade` 随时可能装回 7.0.14 系并重写 extlinux 配置**，一次普通升级就能把
>    在跑的 7.2.10 顶掉（模块目录还在，但引导条目指向 7.0.14）；
> 3. 用户态服务是 svesnav 那套（`matepad-dby-w09 1.38`、`libcamera-matepad 0.7.2+matepad1`、
>    `matepad-hexagonrpc`），**内核是我们自己的** —— 所以「服务活了但功能不对」时，
>    先查是哪一侧的版本不匹配，不要一上来改代码。
>
> 结论：**这台机器不是「某个 pin 住的发行版」，是 svesnav 镜像 + 自编 7.2.10 的叠加态。**
> 讨论"现在什么阶段"必须以 `uname -r` 为准，不能以 dpkg 为准。

### 12.3 「`build/xxx.ko` 存在」≠「功能可用」

build 目录里混着**旧配置时代**的 .ko，`.config` 早把功能关了、文件还躺着。设备上
`modprobe dm-crypt` 能成功，是因为 `/lib/modules` 里是更早一版模块 ——
**一旦刷新内核 + 同步新模块集，这些功能反而会消失**。

**判据永远是 `.config` 里的 `CONFIG_X=`，不是文件在不在。** 已按此补齐：

| CONFIG | 之前 | 补上后 |
|:--|:--|:--|
| `DM_CRYPT` / `DM_VERITY` | is not set | LUKS、dm-verity |
| `CIFS` | is not set | 挂 NAS / Windows 共享 |
| `ZRAM` + `ZSMALLOC` | is not set | 内存压缩 |
| `WIREGUARD` | is not set | VPN |
| `VXLAN` / `IPVLAN` / `DUMMY` | is not set | docker overlay、macvlan |
| `XFS_FS` / `NFSD` | is not set | 外接 XFS、NFS 服务端 |
| `F2FS_FS` / `EROFS_FS` / `FS_ENCRYPTION` / `ANDROID_BINDER*` | is not set | 鸿蒙分区 + Waydroid（见第十章） |

成因：这份 `.config` 继承自上游配方，目标只是「能开机、桌面能起来」，存储后端/容器网络/VPN
默认不选。**「对齐上游」永远不会暴露它们，只有拿真机当日常电脑用才会撞上。**

### 12.4 DTB 不是 `make` 出来的

`linux-7.2.10/arch/arm64/boot/dts/qcom/` 里**没有** dby 的 dts，实际用
`dby-w09-kernel-main/dts/*.dts` 走 **cpp + dtc 手工编**：

```sh
cpp -nostdinc -I ~/src/private/dtbbuild-rtc -I <kernel>/include ... | dtc -O dtb -o out.dtb
```

`-I` 必须指向 `~/src/private/dtbbuild-rtc`（含 `slpi_mem` 标签）。用 `dtbbuild5` 会报
`remoteproc@5c00000: Reference to non-existent label "slpi_mem"`。
`make arch/.../xxx.dtb` 会路径双拼失败。

改完用 `cmp -l old.dtb new.dtb` 确认只差预期字节（对焦极性那次只差 1 字节）。

### 12.5 FIT 打包与回退

`bash deploy.sh --no-reboot`：编 DTB → 合 Image/DTB/ramdisk → `mkimage` 打 `.itb`
→ 替换 SD 卡 `/dby-w09-kubuntu.itb`。**apt 装不了内核，只能这么刷。**

`extlinux.conf` 的 `KERNEL` 行只指这一个路径，覆盖坏了就起不来，`panic=10` 会让它反复
重启。三层防护：

| 层 | 组件 | 作用 |
|:--|:--|:--|
| L1 启动 | `dby-rollback` | 带 md5 与元数据的 FIT 快照库，`--to` 一键回退 |
| L1 启动 | `dby-boot-marker` | 开机 90 s 后把当前镜像标 `good`，给 `--auto` 可信目标 |
| L3 运行时 | `dby-repair` | 收敛式修复（远程处理器/PCIe/蓝牙/音频/相机/传感器/桌面） |
| L2 配置 | — | **未做**：`/etc`、`/usr/local` 变更前快照 |

存储 `/var/lib/dby/snapshots/`（`<id>.itb` + `index.tsv`，TSV 不用 python/jq，busybox 能读）。
状态机 `testing` → `good` / `bad`，`--auto` 只认 `good`；`bad` 不自动改回（「回退后又坏」
要人来判断）。实测 8 个快照 md5 全通过，往返 `29df419f → a3bc0e3c → 29df419f` 精确还原。

**仍缺**：U-Boot `bootcount` + `altbootcmd` 自动回退。当前 U-Boot 2026.10 未暴露
`u-boot,bootcount` 节点、也没有 `fw_printenv`，所以内核起不来时仍需人工（拔卡改
`extlinux.conf` 的 `KERNEL` 行，或串口登录后 `dby-rollback --to N`）。要做成真自动
需要重编 U-Boot 打开 `CONFIG_BOOTCOUNT_LIMIT`。

### 12.6 打包链上的三个坑

1. **单元模板占位符必须在 `cmp` 之前渲染**。`units/*.service` 里有
   `User=@DESKTOP_USER@` / `XDG_RUNTIME_DIR=/run/user/@DESKTOP_UID@`。
   `install.sh` 一直有替换逻辑，但 `units/dby-setup.sh`（`.run` 包用的安装器）原本是
   `install -m 644` 直拷 —— **凡是用 .run 装的机器，`matepad-cctd` 全部 217/USER 起不来**。
   修好后端到端验证：把模板丢给 `dby-setup --dry-run` 输出「全部 1 个文件已是最新」。
2. **`mk-bundle.sh --refresh` 会把模板污染成实值**。`--refresh` 从设备抓单元，设备上的
   是已渲染的（`User=reykawn` / uid=1000），打进包下一台机器就写死别人的用户名。
   refresh 之后必须用 `units/` 模板盖回 `bundle/`。
3. **自解压载荷切分不能用行号**。载荷是二进制 tar.gz，`grep -q` 会吐
   `binary file matches`，行号不可靠。必须 `grep -abo` 取字节偏移 + `tail -c +偏移`。
   另外**一条管道里串两个 `tar czf -` 会静默丢第二个**（tar 读到第一个归档结束标记就停）。

---

## 十三、还没做的，和为什么不做

| 项 | 状态 | 卡在哪 |
|:--|:--|:--|
| 1080p 以上硬解 | **不做** | 固件 1.0.96 上限；换固件要合法来源，换错连 720p 一起废 |
| 快充 SCP | **不做** | 双端（上游与本机）都缺 FSA9685/RT9759 驱动 + SCP 直充框架，数天工作量 |
| NPU | 不做 | 未配置 |
| 笔边缘倾斜补偿 | **不做** | 上游也没做；需要原始 AFE 信号（下边缘 40–60 px 偏差是面板/固件特性） |
| hibernation | **不追** | 上游自己写「启动期恢复失败」，追它等于引入新故障 |
| DP Alt Mode | **已启用 + bound**（stage2 `85a13139`） | 见 9.5。**待插显示器实测**，当前无硬件 |
| 磁吸键盘 / MT5727 无线供电 | **代码与链路已清零** | BlueZ 5.72 的 HOGP 补丁已编进 `bluetoothd`（`strings \| grep -c "enabling notifications anyway"` = 1），`mt5727-bt-link` = `SUCCESS`，udev → 驱动 `MT5727_EVENT` 链路完整。只缺一个物理键盘来验 |
| RTC 闹钟唤醒 | **可用（2026-11-23 17:12 实测）** | `rtcwake -m mem -s 60` → `success=1` / `fail=0` / `failed_resume=0`，闹钟 +61 s、实际迟 2 s 醒，中断 2→3，`uptime` 与 epoch 对账一致；DP 镜像下醒来面板 1/1/1/1。见 7.5 |
| 触摸分段线性校准 | dts 是 5×7 = 35 点（比 CoWave 的 3×3 细），**待上机验证** | 依赖 `NT36523_THP1300.bin` 固件，换固件必须重测 |
| 触摸多频抗干扰 | 未做（优先级低） | 需要 THP 功能位 bit6/bit12 的等价实现 |
| 色卡标定 | 未做（优先级低） | 需 `libcamera-tools` + D65 光源跑 `ctt` |
| 鸿蒙 `/data` rw | **待重启验证** | 镜像 `c6dadf4f` 已落盘 |
| Waydroid | 独立项目 | 门槛已清（见 10.7），要加 repo、下 ~1 GB 镜像、与 docker iptables 共存 |
| U-Boot bootcount 自动回退 | 未做 | 需重编 U-Boot 开 `CONFIG_BOOTCOUNT_LIMIT` |
| L2 配置快照 | 未做 | `/etc`、`/usr/local` 变更前快照 |

---

## 附录 A：已推翻的错误结论（防重犯清单）

这些判断**都曾经被写进文档并当成结论**，后来被实测推翻。列在这里是为了下次不要重走。

| # | 错误结论 | 现行结论 | 怎么被推翻的 |
|:--|:--|:--|:--|
| 1 | USB3 崩溃是「QMP PHY 未 probe 被 NULL 解引用」 | **dwc3 reg 窗口 0xcd00 < `DWC3_LLUCTL` 0xd024** | 从鸿蒙 adb 抠 Oops 的 pc/寄存器/机器码 + `addr2line` |
| 2 | 「降 high-speed 就好了」= 找到原因 | 那只绕开了崩溃代码路径（三条件之一） | 同上 |
| 3 | dwc3 冷启动慢是「deferred 队列没人踢」 | 主因是 **PHY 是模块 + `/lib/modules` 22 s 才可见** | 拆环后仍 26 s，才去查配置 |
| 4 | 真因是「fw_devlink 环」 | 环是真的，但**不是瓶颈** | `PHY_QCOM_QMP_COMBO=y` 后 1.98 s |
| 5 | 鸿蒙 `/data` 开了 FBE，「只能回鸿蒙 adb 拉」 | **这条本来是对的**：`/data` 根目录与 `/data/media` 确实没加密，但 `media/0`、`app`、`cache` 等用户目录**全是 fscrypt 密文名**，用户文件仍然只能回鸿蒙拉 | 挂上后 `ls /mnt/harmony/media/0` 全是 32 字符 Base64 |
| 6 | 「取消锁屏密码就不加密了」 | DE 用 TEE 密钥与密码无关；只有 `format data` 能变明文 | AOSP FBE 文档 |
| 7 | 「第三方 recovery 能解密 data」 | TWRP 官方：per-device，华为机型基本无解 | TWRP 官方页面 |
| 8 | f2fs rw 会「悄悄迁走 checkpoint 布局」 | **不会**：crc 落点取自 `ckpt->checksum_offset` 自身 | 读 `do_checkpoint()` / `update_ckpt_flags()` / `__bitmap_ptr()` |
| 9 | 麦克风不可用 / 只有 2 路 | **四路 AMIC 全通** | 改走 AMIC，废弃整条 DMIC 路线 |
| 10 | DMIC 是正路，要补 dmic3/dmic4 pinctrl | 原厂录音时 DMIC 通路**全关**，VA macro 也不用 | 原厂 mixer 真值（`ADC1-4_MIXER` 全 On、`DMIC*` 全 Off） |
| 11 | 「4 秒触摸空窗」是我们的 bug | 原厂 `THP_AFE_STATUS_SOS` 重置后**故意屏蔽上报 1.4 s**，且是偶发（~10% 亮屏周期） | 鸿蒙侧日志 |
| 12 | 笔边缘补偿做不到 | **已实现**（1599 帧真值拟合仿射映射） | `pen_diag` 实测 |
| 13 | RTC 没有电池 | 缺 **SDAM offset**（`nvmem-cells`），`hwclock -w` 报 ENODEV | `RTC_SET_TIME` 报错码 + 补 dts 后一致 |
| 14 | 休眠坏了 | **一直是好的**，睡 140.8 s；「连不上」是 WiFi/USB 断电的必然 | 看 `PM: suspend entry (deep)` + resume 后零错误 |
| 15 | 屏幕「右半屏稀疏短横线」是我们的常驻缺陷 | 上游实测现象，**我们复现不了**；实际是 SD SDR104 耦合干扰、部分启动才偶发 | 按概率排查后发现用户根本看不见 |
| 16 | 环境光要用 `tcs3408` | SEE 里叫 `ambient_light`（华为 SLA1073SC），`"*"` 通配查不出来 | 按名字逐个查 |
| 17 | 色温功能要做到 KWin `paintScreen` 里 | 用 **Night Color + CRTC gamma LUT**；自编效果因原地合成与旋转裁切必然坏 | 两个 bug 的机理分析 + 已废弃实现 |
| 18 | 摄像头偏绿是驱动问题 | 缺 `hi846.yaml`；且普通 3×3 CCM 治不了（AWB 没收敛） | 用对角 CCM 后画面回中性 |
| 19 | 让 sensor 硬件翻转、应用不用翻 | libcamera 配置时会把 VFLIP 复位成 0；两帧不是镜像关系 | `--get-ctrl` 前后对比 |
| 20 | 数字增益高只是「画质差一点」 | 2.5× 数字增益 + 曝光只用 25% 是噪点主因（−80% 靠采集端） | 五组对照实验 |
| 21 | 对焦马达坏了 / 没有马达 | `powerdown-gpios` 极性反了，镜片一直在待机 | `gpio154 out low` + `cam-vaf disabled` |
| 22 | 1080p 硬解「跑不起来」 | 是**固件边界**，能协商资源但不吐帧 | 720p 全通 |
| 23 | WiFi 起不来是 PCIe 供电/芯片挂死 | 固件竞态：builtin 1.47 s probe 时 rootfs 还没挂 | 固件进 initramfs 后 1.41 s 成功 |
| 24 | `ls build/xxx.ko` 存在 = 功能可用 | 判据是 `.config` 的 `CONFIG_X=` | 同步新模块集后功能反而消失 |
| 25 | 「设备是 Ubuntu 26.04」 | **24.04.5 noble**（26.04.1 是插着的安装盘） | `lsb_release` |
| 26 | `youzjuzi/*` 是我们的主仓库 | **四个上游都不是我们的**，`-main` 是 zip 解包后缀 | 用户当面纠正 |
| 27 | 「rw 挂载是安全的，`do_checkpoint()` 沿用 `checksum_offset` 写 crc，不会迁移布局」 | **rw 会毁分区**，summary journal 的内容本来就解释不了，写回等于用垃圾覆盖 | 放行 checkpoint 后报 `invalid journal entries nats 349`；手解 summary 块发现 349×13=4539 B 装不进 4 KB 块 |
| 28 | 「`using deprecated layout of large_nat_bitmap` 是唯一的坎」 | 后面还有两道：journal 内容读不出来、丢了 journal 后 SIT 计数自检不过 | 逐层实测：`invalid journal entries nats 349` → `SIT is corrupted node# 447393 vs 447056` |
| 29 | 「厂商按 16 KB 页排 journal，位置整体错位」 | **位置没错**，`sum_journal_size` 就是主线的 507（summary 从 1014 起、439 条在 4091 处截断）；错的是 journal **内容**解释不了 | 暴力扫 7 字节 summary 串 + NAT 表反查 6 条全不符 + `data_sum_blocks` 反推 = 2 与盘上 `total_block_count=4` 吻合 |
| 30 | 「按经典 `struct f2fs_checkpoint` 解析块 512 全是垃圾，说明块选错了」 | **结构偏移错了**：本树 `MAX_ACTIVE_LOGS=16`（NODE/DATA 各 8），`ckpt_flags` 在 +132 不在 +72 | 用 `ckpt_flags==0xc44 / total=4 / start_sum=1 / valid_node_count==报错里的 447056` 四点互证 |
| 31 | 「RTC 定时唤醒不可用（`rtcwake` 报 `Invalid argument`，rtc0 没有 `wakealarm`）」 | **可用**。根因同第 13 条：SDAM `rtc_offset` 没补之前 `rtc0` 连 `wakealarm` 文件都不存在，`rtcwake` 必然 `EINVAL`。补上后 `rtcwake -m mem -s 60` 一次通过（`success=1`、闹钟 +61 s 实际迟 2 s 醒、中断 2→3、`uptime` 对账一致） | 补 dts 后 `wakealarm` 出现，先设 +8 s 看中断 1→2，再真睡 60 s 验 `suspend_stats` |

---

## 附录 B：上游项目索引

| 仓库 | 用途 | 许可 |
|:--|:--|:--|
| `youzjuzi/dby-w09-linux` | 树外驱动、bundle/rootfs 构建器、SD 安装器 | GPL-2.0-only |
| `youzjuzi/dby-w09-kernel` | 7.2.10 补丁集（`0001–0015`）+ dts（我们的基线） | GPL-2.0 |
| `youzjuzi/dby-w09-uboot` | U-Boot v2026.10 | GPL-2.0+ |
| `CoWave-Fall/linux-on-arm-matepad11` | 7.3.1 / Arch + Plasma 6，独立移植（磁吸键盘、RTC 闹钟、触摸校准的来源） | 见其仓库 |
| `svesnav/{kubuntu-dby-w09,linux-dby-w09}` | 7.0 / Kubuntu（DP Alt Mode、Venus EOS 的来源） | 见其仓库 |

**补丁集铁律**：`~/src/k72/linux-7.2.10` 必须能用 `patches/0001..0015` **零 fuzz 重放**得到，
否则就是不可复现的私有状态。校验手法：

```sh
cd ~/src/k72/verify && rm -rf linux-7.2.10 && tar xf ../../linux-7.2.10.tar.xz
cd linux-7.2.10 && for p in ~/src/dby-w09-kernel-main/patches/00*.patch; do
  patch -p1 --batch --fuzz=0 --no-backup-if-mismatch < "$p" || echo "FAIL $p"; done
find . -name '*.rej'
```

`0013` = ESD 恢复（TLMM 135/136，双高 1 秒 debounce，5 次/60 秒预算）；
`0014` = 30/60/120 三档（同 pixel clock，只改 VFP，写入点移到 sleep-out 前）；
`0015` = reboot-mode 只在 `SYS_RESTART` 写 magic —— **本设备无 reboot-mode 节点，
零实际作用**，纯对齐。

**任何手改必须先写成补丁再进树。** 上一轮就翻过车：树里混进手改（`connector` 字段、
`dby_w09_vrefresh`、三档表、`i==23` 索引改写），导致 `0014` 打不上，别人拿到也复现不出镜像。


