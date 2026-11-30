# DBY-W09 装机应用：设计论述

日期：2026-11-24
状态：设计稿。前置事实全部已实测，标注了来源。
目标：给已 root 的 DBY-W09 一个应用，把「原生 aarch64 rootfs」变成「完整移植功能的 Linux」。

---

## 0. 结论先行

**做，但不是一个 App，是「外壳 + 引擎 + payload」三层，且内核不在 rootfs 里打。**

三条决定性判断：

1. **引导链的真相比 `PLAN-UBUNTU-2026-11-24.md` §1 记的好得多。** 那份文档写于 04:41，
   它认为「要改内部 `boot` 镜像、保留 header v2 和 AVB footer」——**这个结论已被推翻**。
   真实链路是 `recovery` 分区里的 U-Boot 从 SD 卡 p1 读 FIT。于是：
   **`boot`/`ramdisk`/`dtbo` 一个字节都不用碰，换内核只是换 SD 卡上一个 `.itb` 文件。**
   安装器的风险面因此下降一个数量级（详见 §2）。

2. **「给 rootfs 打内核补丁」这句话，正确的对象不是内核。**
   内核 + DTB + initramfs 全在 SD 卡根目录的 `.itb` 里，与 rootfs 无关。
   真正要注入 rootfs 的是**模块、固件、userspace、系统集成**四类（§3）。
   这让 rootfs 可以保持干净，卸载也变成「删几个目录」。

3. **「任意 rootfs」做不到字面意义，但能做到一个明确契约内的任意 rootfs。**
   契约 = aarch64 + glibc + systemd + (ext4|f2fs|squashfs|erofs) + PipeWire。
   出圈的部分（Alpine/openrc、musl、btrfs 根）要额外处理，不能假装免费（§4）。

---

## 1. 「应用」这个词要先拆开

用户要的是四件事 + 一个长期功能：

| 能力 | 一次性/常驻 | 跑在哪一侧 | 风险 |
|:--|:--|:--|:--|
| 检测环境、判断能不能装 | 一次性 | 鸿蒙 root | **零**（只读） |
| 配置用户、密码、WiFi、主机名 | 一次性 | 鸿蒙 root | 零 |
| 注入移植层到 rootfs | 一次性 + 升级时 | 鸿蒙 root | 低 |
| 写引导（U-Boot / misc） | 一次性 | 鸿蒙 root | **中**（唯一有砖风险的一步） |
| 切换系统 / 查状态 | 常驻 | 两侧都要 | 零 |

结论：**应用的主体是安装器，不是日常工具。** 装完之后用户碰的是 Linux 桌面，
只有「切回鸿蒙」「看看装好没」会再打开它。这决定了架构：**安装流程要一次跑完、
可断点续、失败可回滚；切换器要极小、极可靠。**

---

## 2. 引导链：当前唯一真相（这决定整个方案的风险）

```
电源键
└─ ABL（华为 bootloader）
     ├─ misc.command == "boot-recovery"
     │    → recovery 分区 = U-Boot 2026.10
     │         └─ bootmenu（10 s 盲等，stdin 只有串口和音量键）
     │              └─ boot_linux = ext4load mmc 0:1 ${fit_addr} /dby-w09-kubuntu.itb
     │                   └─ bootm → Linux 内核（Image.gz + DTB + initramfs 都在 itb 里）
     │                        └─ initramfs 按 LABEL 找根 → switch_root
     └─ misc.command 为空
          → boot 分区 = HarmonyOS（原厂三镜像，必须保持原样）
```

**由此得到的四条硬结论：**

| 结论 | 含义 |
|:--|:--|
| `boot`/`ramdisk`/`dtbo` 只供鸿蒙 | 安装器**不写**这三个分区，也就没有 AVB footer 风险 |
| 内核升级 = 覆盖 SD 卡上的 `.itb` | 装完以后任何内核更新都**不碰内部存储**，零砖风险 |
| 装 Linux 需要写的内部存储只有 `recovery` | U-Boot，一次性；且写坏能靠「音量下 → fastboot」救 |
| 切系统 = 写 `misc` 前 32 字节 | 不需要 U-Boot 参与，不需要重启两次 |

**`PLAN-UBUNTU` 里那段「header v2 + AVB footer + DTBO 规则」的高风险描述，
对本方案不适用。** 那是另一条（svesnav 的 ABL 直启）路线的代价。我们走 U-Boot，
代价转移到了「刷一次 recovery」。

---

## 3. 「打补丁」的准确分解：五层，只有三层与发行版有关

| 层 | 内容 | 落点 | 与发行版的关系 |
|:--|:--|:--|:--|
| **L1 引导** | `Image.gz` + `dby-w09.dtb` + initramfs，打成一个 `.itb` | **SD 卡 p1 根目录**（不在 rootfs 里） | **无关** |
| **L2 模块** | 19 个 `.ko` + `modules.dep`/`alias`/`builtin` | `<root>/lib/modules/7.2.10-dby-w09/` | 无关（release 名固定） |
| **L3 固件** | 29 MB：adsp/slpi/venus/ath11k/QCA6390/htbt + a650_zap | `<root>/lib/firmware/` **且** 必须同时进 initramfs | 无关 |
| **L4 userspace** | 笔桥、滑动提频、护眼、MTP、音量键、自检、电源策略、相机调参 | `<root>/usr/local/{bin,sbin,libexec,lib,share}` | **半相关**（见 §4.2） |
| **L5 系统集成** | systemd 单元、udev 规则、modprobe.d、sysctl、WirePlumber、kwinrc | 各自标准路径 | **强绑定**（systemd-only） |

**L3 为什么必须双份**：所有需要固件的子系统都在 rootfs 挂载**之前** probe
（venus 0.6 s、slpi 0.77 s、htbt 1.15 s、ath11k 1.44 s，而 root 挂载在 1.7 s），
且 `CONFIG_FW_LOADER_USER_HELPER_FALLBACK` 没开 ⇒ 拿不到固件就永久放弃、不重试。
所以 initramfs 必须自带。这解释了为什么 itb 有 34 MB。

> 可选优化：把固件单独做成一个小分区（squashfs，压缩后约 10 MB），
> initramfs 在 0.3 s 就把它挂到 `/lib/firmware`。这样 itb 能瘦到 4 MB，
> 固件还能独立更新。代价是多一个分区。**不建议第一版做**，但记在这里。

---

## 4. 必须诚实划出的边界

### 4.1 rootfs 契约（写进应用的验收条件）

满足即开箱可用：

- `aarch64`
- **glibc**（musl 不行：Alpine 需要另编全部 userspace）
- **systemd**（openrc/s6/runit 不行：L5 全是 `.service`）
- 根文件系统是 **ext4 / f2fs / squashfs / erofs** 之一
  （内核里这四个是 `=y`；**btrfs/xfs/overlayfs 是 `=m`**，必须额外塞进 initramfs 才能当根）
- PipeWire + WirePlumber（音频增益规则按 0.3.x/0.4.x 的 lua 格式写）
- 内核 release 必须是 `7.2.10-dby-w09`（模块才认）

不满足时的降级：

| 不满足 | 会失去什么 | 能否补 |
|:--|:--|:--|
| 非 KDE 桌面 | 夜览（KWin Night Color）、自动亮度 KCM、平板设置面板 | 触摸/笔/音频/电源/MTP 照常 |
| 非 Plasma 5.27 | 上面几项全部，且 KCM 二进制 ABI 不匹配 | 要重新适配 |
| 没有编译器 | 传感器守护、自动亮度、电源键手势、KCM 编不出来 | **建议 C 组件 Python 化（§4.2）** |
| btrfs 根 | 起不来 | 把 btrfs.ko 塞 initramfs |

### 4.2 一个真实的工程债：`install.sh` 里有 6 处编译

`install.sh`（820 行、21 步）是目前唯一的安装器，但它**在目标机上编译**：

- `gcc` 编 `matepad_sensord.c`、`matepad_autobright.c`、`matepad_volkeys.c`
- `cmake` 编两个 KCM（`kcm_matepad_autobright`、平板设置面板）

这意味着「给一个干净 rootfs 打补丁」实际上要求目标机装 `build-essential` +
`libsystemd-dev` + KF5 头文件。对官方模板没问题（我们预装），
**对用户自己的 rootfs 就是一道门槛**。

**改进方向（我建议做，且这是提升可移植性最有效的一刀）**：

| 组件 | 现在 | 改成 | 代价 |
|:--|:--|:--|:--|
| `matepad-sensord` | C + libsystemd | Python + `dbus` / `pydbus` | 低频事件，CPU 不值一提 |
| `matepad-autobright` | C + libsystemd | Python（200 ms 轮询，本来就是） | 同上 |
| `matepad-volkeys` | C + EVIOCGRAB | Python + `evdev`（需 python3-evdev） | 抓独占设备，需验证 |
| `kcm_*`（2 个） | Qt5/KF5 插件 | **不做 GUI**，改用 D-Bus 接口 + 配置文件 | 用户少一个设置页，功能不丢 |

笔桥 `matepad-pen.py` 本来就是 Python 且实测 CPU 1.6%，这条路已被验证。

---

## 5. 应用架构：三层，界面与逻辑彻底解耦

```
┌────────────────────────────────────────────────────┐
│  外壳（三个可替换的皮，共用同一个引擎）                 │
│    CLI:  su -c sh dby-install          （今天就有）  │
│    WebUI: 本地 httpd + HTML            （零 SDK）    │
│    APK:   200 行 Kotlin，只嵌 WebView  （最后做）     │
└───────────────────────┬────────────────────────────┘
                        │  参数 → 退出码 + JSON 状态文件
┌───────────────────────▼────────────────────────────┐
│  引擎 dby-engine（root，纯 sh + python，不依赖发行版） │
│    doctor     环境检测 → 能不能装、缺什么              │
│    plan       生成安装计划（选载体、选 rootfs、选桌面）  │
│    provision  用户名/密码 hash/hostname/WiFi/locale    │
│    inject     把 payload 按 manifest 落到目标 rootfs   │
│    boot       写 recovery、写 misc、装切换器           │
│    verify     装完自检（鸿蒙侧能查的部分 + selfcheck）  │
└───────────────────────┬────────────────────────────┘
                        │
┌───────────────────────▼────────────────────────────┐
│  payload（版本化，一个 tar.zst + manifest.json）       │
│    boot/       dby-w09-<ver>.itb                    │
│    modules/    19 个 .ko + 预生成的 dep 文件          │
│    firmware/   29 MB                                │
│    userspace/  bin sbin libexec lib share            │
│    system/     units udev modprobe sysctl wp kwin    │
└────────────────────────────────────────────────────┘
```

**`manifest.json` 是让「任意 rootfs」成立的技术核心**——每个文件带适用条件：

```json
{ "path": "usr/local/lib/matepad/matepad-pen.py",
  "mode": "0755", "sha256": "…", "critical": true,
  "when": { "desktop": "any" } }

{ "path": "etc/wireplumber/main.lua.d/51-dby-s16.lua",
  "mode": "0644", "critical": false,
  "when": { "wireplumber": ">=0.4,<0.5" } }

{ "path": "usr/local/sbin/matepad-volkeys",
  "mode": "0755", "critical": false,
  "when": { "desktop": "kde", "plasma": "5.27" } }
```

引擎读 manifest、探测目标机、只落满足条件的条目。这样才能「同一份 payload
喂给 Ubuntu / Debian / Arch，各拿各该拿的」。

### 5.1 引擎的两个设计原则（决定成败）

**原则一：chroot 进目标 rootfs 执行，而不是「预生成文件再拷进去」。**

我最初的想法是"离线放置"——因为直接 `exec /mnt/root/usr/sbin/depmod` 必然失败
（ELF 的 interpreter 写死为 `/lib/ld-linux-aarch64.so.1`，而鸿蒙宿主只有 bionic 的
`/system/bin/linker64`）。但**鸿蒙的 toybox 自带 `/system/bin/chroot`**（2026-11-20 实测），
chroot 之后 rootfs 自带 ld-linux，同架构自洽，`depmod`、`systemctl enable`、
`chpasswd`、`apt` 全都能真跑。

这比预生成方案好得多：

| | 预生成文件 | chroot 内执行 |
|:--|:--|:--|
| 模块依赖 | 要保证 release 名与 dep 文件严格对应 | `depmod` 真跑，不可能错 |
| systemd enable | 手搓符号链接，还要处理 preset/mask | `systemctl enable` 真跑 |
| 用户密码 | 自己算 `$6$` hash | `chpasswd` 真跑 |
| 装桌面环境 | **做不到** | `apt install kde-plasma-desktop` |
| 版本漂移 | 无 | 无（用的是目标机自己的工具） |

前提与坑（全部来自 2026-11-20 的实测）：

- rootfs 必须放在**真实块设备**上（SD 卡 ext4 正好符合）。**不能放 `/sdcard`**——
  那是 FUSE，`chmod` 和属主全丢，chroot 起来全 `Permission denied`。
- 若 rootfs 在 `/data` 下，Android 给的是 `nosuid,nodev`，`su`/`passwd` 全废，
  要 `mount -o remount,dev,suid /data`，完事再收回去。**SD 卡 ext4 天然没这问题。**
- chroot 里要 `bind` 挂 `/proc`、`/sys`、`/dev`、`/dev/pts`。
- 要往 rootfs 的 `/etc/group` 加 `aid_inet:x:3003:root`，否则 chroot 里所有 socket 都
  `Permission denied`（Android 用 gid 而非 capability 管网络）。
- 不要用 proot：我们有真 root，proot 会掉一半性能且看不到真 `/data`。

**原则二：鸿蒙侧的运行时只用 toybox。**
HarmonyOS 自带 `/system/bin/toybox`（`dd`/`tar`/`sha256sum`/`mount`/`cp`/`find`/`chroot` 都有），
但**不保证有 zstd，也不保证有 python3**。所以：

- payload 继续用 **`.tar.zst`**，解压靠**自带**的静态 `zstd` + GNU `tar`
  （`rootfs-src/payload/bin/`，2.9 MB，见 §10.3）。不为了兼容把它降级成 `.tar.gz`：
  体积会从 2.9 MB 工具换来 1.5 倍的镜像体积，且 tar.gz 同样躲不掉「toybox 的 tar 丢 capability」
- 鸿蒙侧引擎写成 `sh`；Python 只在 chroot 内用（那里必然有）
- `mke2fs` 不保证存在 ⇒ 分区格式化交给 `mkfs.ext4`，若没有则退回
  `mke2fs -t ext4`；两者都缺时提示用户用 PC 端脚本（这是唯一可能需要 PC 的场景）

### 5.2 载体：APatch 模块 + 一个小 APK

这台机器的 root 是 **APatch（KernelPatch）**，不是纯 Magisk（2026-11-18 实测，
`su -c` 上下文是 `u:r:magisk:s0`，但 `/data/adb/ap/bin/apd` 存在）。这决定了应用的形态：

| 层 | 载体 | 能做什么 |
|:--|:--|:--|
| 引擎 + 权限 | **APatch 模块**（`/data/adb/modules/dby-installer/`） | 开机早期就能跑（`post-fs-data` 7.08 s），能做挂载、能持续存在、不需要每次请求 su |
| 外壳 | 普通 APK（请求 `su` 调模块里的脚本） | 只做 UI 与选项收集 |

为什么不用「纯 APK + 每次 `su`」：APatch 模块能在 `post-fs-data` 阶段执行，
那是唯一能干净挂载/替换系统组件的时机（我们 11-18 抓 ICE key 的整套尝试就卡在这个时机上）。
纯 APK 只能等系统起来，做不了某些事。**但装机这件事本身不需要早期时机**，
所以第一版可以只用 APK + `su`，模块留作后续增强。

### 5.3 完整安装流程（鸿蒙侧，一次跑完）

```
① doctor    机型/root/电量/分区/SD 卡/已装状态        （只读）
② partition 写 SD 卡分区表：p1 ext4 LINUX70ROOT + p2 exFAT SHARED
③ rootfs    tar.gz 流式解压进 p1（或用户自备 img/tar）
④ chroot    进去做：depmod、systemctl enable、装桌面（可选）、
            建用户、设密码、写 fstab、生成 SSH host key
⑤ inject    按 manifest 把 L2–L5 落进去（chroot 外直接写文件，更快）
⑥ itb       把 dby-w09-<ver>.itb 拷到 p1 根目录
⑦ boot      写 recovery（U-Boot，只此一次）+ 写 misc
⑧ verify    分区 label、文件存在性、itb 校验、模块 release 名配对
            → 通过后提示「重启进入 Linux」
```

第 ⑦ 步是唯一有砖风险的一步，也是唯一必须「先备份、先确认救砖路径」的一步。
其余七步全部可以反复重跑，最坏结果是 SD 卡上的数据被覆盖。

---

## 6. Doctor：应用最实在的部分（全部只读，零风险）

| 检测 | 命令/路径 | 判据 | 不满足 | 等级 |
|:--|:--|:--|:--|:--|
| 机型 | `getprop ro.product.device` | `DBY-W09` | 别的机型必砖 | **阻断** |
| SoC | `getprop ro.board.platform` | `kona`/`sm8250` | 同上 | **阻断** |
| root | `su -c id` | `uid=0` | 什么都做不了 | **阻断** |
| 电量 | `/sys/class/power_supply/battery/capacity` | ≥ 40% | 刷写中关机 | **阻断** |
| `recovery` 可写 | `/dev/block/by-name/recovery` | 存在且能 open | 装不了引导 | **阻断** |
| `misc` 存在 | `/dev/block/by-name/misc` | 存在 | 切不了系统 | **阻断** |
| SD 卡 | `/dev/block/mmcblk1` | 存在，≥ 8 GB | 没有载体 | 需选择 |
| 卡速度 | `/sys/block/mmcblk1/device/speed` | — | 慢卡体验差 | 提示 |
| SELinux | `getenforce` | Permissive 或可 set | `dd` 被拒 | 需处理 |
| BL 解锁 | 无直接只读判据 | 用「能否写 recovery 成功」反推 | — | 实测 |
| 鸿蒙三镜像完好 | `sha256sum` vs 备份 | 与原厂一致 | 装前要先恢复 | 警告 |
| 已装状态 | SD p1 的 LABEL / itb 存在 | — | 决定 install/upgrade/repair | 分支 |
| UFS 余量 | `df /data` | ≥ 6 GB | UFS 路线需要 | 提示 |

**「能否 root」要如实说**：这不是一个能靠软件检测解决的开放问题。
华为早已停止发放 MatePad 11 的解锁码，`fastboot oem unlock` 需要厂商 token。
所以本应用的前提写死为：**已被解锁且已 root 的 DBY-W09**。
能检测的是「现在有没有 root」「能不能写 recovery」，不能提供的是「如何 root」。

---

## 7. 载体选择（用户唯一要做的重大决定）

| 载体 | 速度 | 容量 | 风险 | 适用 |
|:--|:--|:--|:--|:--|
| **microSD（首选）** | SDR104，实测 100–202 MHz | 32–512 GB | 零（不碰内部存储） | 所有人 |
| UFS 内部分区 | UFS 3.1，快 3–5 倍 | 受 /data 剩余限制 | **高**（动分区表可能毁鸿蒙） | 高级用户 |
| UFS 上的 loop 文件 | 受 f2fs 写路径 bug 影响 | — | 中 | 暂不可用 |

第一版只做 SD 卡。UFS 路线作为「实验性」选项，且必须在应用里明确警告。

---

## 8. 分期与验收

| 阶段 | 内容 | 验收 | 需要设备 |
|:--|:--|:--|:--|
| **P0** | 包形态落地（§11）：`install.sh` 21 步 → `manifest.json`，内核/模块进包，加 `dby-pack` | 干净 rootfs chroot 注入后：文件树 / `depmod` / unit enable 全对，`dby-selfcheck` 仍 64 OK | 否（本地可做） |
| **P1** | `dby-doctor`（只读检测）+ `dby-plan` | 在我们这台机上输出全部通过；在一台假数据上正确阻断 | 是 |
| **P2** | `inject`（离线放置 + 符号链接 enable） | 拿一个干净 `ubuntu-base` chroot，注入后能列出所有文件、模块 dep 正确 | 否（x86 上可用 qemu 或直接看文件树） |
| **P3** | 引导接线：写 `misc`（32 B）＋**必要时**`recovery` | 刷入后能进 Linux；`dby-boot harmonyos` 能回鸿蒙 | 是（**最高风险**） |
| **P4** | `provision`（用户/密码/WiFi） | 首次启动能登录、能连网 | 是 |
| **P5** | WebUI 外壳 | 浏览器打开能看检测报告、点「开始安装」 | 是 |
| **P6** | APK 壳 | 装成图标，内部还是 WebView | 需要 Android SDK |

**P0–P2 完全不需要设备**，可以在今天开始。P3 是所有工作里唯一有砖风险的一步，
也是唯一必须「先有完整备份、先验证救砖路径」的一步。

**P3 的用词要小心，三个东西都叫 boot，只有一个能碰：**

| 对象 | 谁在用 | 安装器 |
|:--|:--|:--|
| `boot` / `ramdisk` / `dtbo` 分区 | ABL 直接启鸿蒙，带 AVB footer | **永远不写**（一个字都不写） |
| `recovery` 分区 | 里面是 U-Boot，`misc=boot-recovery` 才被拉起 | 只在**还没装过 U-Boot** 的机器上写一次；本机已刷过 ⇒ 不写 |
| `misc` 前 32 B（BCB `command`） | ABL 只看这一个字段 | **每次切系统都写**，`dby-boot.sh` 已经在用，零风险 |

所以「要不要碰 boot」的答案分三层：boot 分区**永不**；recovery **本机不必**
（换 U-Boot 版本才需要再写一次）；misc **必写**，但它只有 32 字节、写坏了也只是进错系统，不砖。

---

## 9. 未决议题（需要用户拍板）

1. **优先载体**：只做 SD 卡，还是同时开 UFS 路线？
2. **官方模板要不要做**：内置一个最小可用的 Kubuntu 镜像（约 2.5–3 GB），
   还是只提供「往你现有的 rootfs 里注入」？
3. **C 组件 Python 化**是否现在做（提升可移植性，但要重写并上机验证 4 个组件）？
4. **U-Boot 要不要换**：现在跑的是 svesnav 编的，env 不可存、菜单 10 s 盲等。
   换成我们编的才能改（省 9 秒、音量上作第二入口），但要再刷一次 recovery。
5. **界面形态**：先 CLI、先 WebUI、还是直接上 APK？

---

## 10. 镜像来源定稿（2026-11-24 19:5x）

**原则：Ubuntu 只认官方原版；Debian 与 Kubuntu 由我们自己用官方源构建。**
第三方预构建（svesnav 三仓、Droidspaces 系）全部弃用 —— 不是因为技术不行，是
**再分发条件不明确**；镜像用官方源自己构建，来源和许可都清楚。

### 10.1 Ubuntu 24.04：官方原版，已下载并校验

| 文件 | 体积 | 形态 | sha256 |
|:--|:--|:--|:--|
| `ubuntu-24.04.5-preinstalled-desktop-arm64+raspi.img.xz` | 3.1 GB | 整盘（已装好的 GNOME 桌面） | `f4a333ec…ac823a` ✅ 与官方 `SHA256SUMS` 逐字节一致 |
| `ubuntu-24.04.5-desktop-arm64.iso` | 3.97 GB | live ISO（备用，未下载） | — |

已装盘镜像比 live ISO 更适合提取 rootfs：它已经是「装完的系统」，只有下层的 GNOME 要换。

### 10.2 Debian 12 与 Kubuntu 24.04：自建（`rootfs-src/build.sh`）

两者官方都**不提供** aarch64 桌面 rootfs：
- Debian 不做 arm64 live（`current-live/arm64` 为空），`current/arm64/iso-*` 只有安装器且已推到 13.8
- Kubuntu 的 `cdimage/releases/24.04/` 里 arm64 条目 = **0**，kubuntu.org 只发 amd64

所以按「官方源 + 官方元包」自建，这不是拼装，是官方组件的官方组合：

| 目标 | 基底 | 桌面 | 说明 |
|:--|:--|:--|:--|
| Debian 12 | `debootstrap bookworm` @ `deb.debian.org` | `task-kde-desktop` + `kde-standard`（Plasma **5.27**） | 5.27 与我们移植层（KF5 5.115 / WirePlumber 0.4）**完全对齐** |
| Kubuntu 24.04 | `debootstrap noble` @ `ports.ubuntu.com` | `kubuntu-desktop`（官方元包 1.451，arm64 universe 存在） | 与平板现在跑的发行版同源 |

**构建机制**（本机 x86_64 → arm64）：
`debootstrap --arch=arm64 --foreign` 下第一段 → chroot 内跑 `--second-stage`（
靠 `qemu-user-binfmt` 的 `qemu-aarch64`，`flags: POF` 里的 `F` 保证 chroot 里解释器路径固定）
→ chroot 内 `apt-get install` 真跑 dpkg 与 postinst。

坑已在脚本里处理：`policy-rc.d` 返回 101 阻止服务在构建期启动、`/proc /sys /dev/pts` 必须挂、
`Acquire::Retries` 抗网络抖动、`DEBIAN_FRONTEND=noninteractive`。

**产出**：`images/<name>-rootfs.tar.zst` + `.sha256` + `.json`（含 sha256 / 包数 / 未压缩体积）。
选 `tar.zst` 而不是 img：安装器只负责「把树铺到分区」，分区大小由用户卡决定，
不需要预先定死 9.58 GiB 的镜像几何 —— 这正是 svesnav 那套 `img.xz` 的死板之处。

**代价**：qemu 模拟下装 2000+ 包，预计 **1–3 小时/个**，磁盘峰值 ~11 GB/个。
脚本按「建 → 打包 → 删工作树」串行跑，两个目标可在 21 GB 空闲里跑完。

### 10.3 解包工具：payload 自带（2026-11-25 01:5x 完成，缺口关闭）

`tar.zst` 在鸿蒙侧解压需要 `zstd`，而 toybox 没有。**决定：不解出 `.tar.gz`（体积翻倍），
由 payload 自带静态工具。** 实现在 `rootfs-src/payload/`：

| 文件 | 体积 | 形态 |
|:--|--:|:--|
| `bin/zstd` | 1.45 MB | zstd 1.5.7，`-static`，aarch64，BSD-3 或 GPL-2 双许可 |
| `bin/tar` | 1.39 MB | GNU tar 1.35，`-static`，aarch64，GPL-3.0+ |
| `unpack.sh` | 2 KB | 校验 → fifo 双端取退出码 → `--xattrs` 铺盘 |
| `SHA256SUMS` / `README.md` | — | 清单与说明 |

合计 **2.9 MB**，`readelf -d` 无 `NEEDED`，不依赖宿主 loader。构建脚本
`rootfs-src/build-payload-tools.sh`（交叉编译 + 自检，源码 URL 与缓存都在里面，
发二进制时它就是 GPLv3 的对应源码入口）。

**为什么 tar 也自带**：不止是「toybox 有没有 tar」的问题——两个自建产物里有
**6 个文件带 `security.capability`**（`ping`、`kwin_wayland`、`start_kdeinit`、
`org_kde_powerdevil`、`ksgrd_network_helper`、`gst-ptp-helper`），`/var/log/journal` 还有
access + default 两条 POSIX ACL。丢 capability 是**静默故障**：KWin / powerdevil 起不来，
没有任何报错指向解包。自己带的 GNU tar 用 `--xattrs --xattrs-include='*'` 原样铺回。

**编译期两个坑**（写进脚本注释了）：
1. 交叉编译时 gnulib 猜「mktime 坏」→ 自带 `mktime.c` 导出 `__mktime_internal`，与 glibc 2.43
   `libc.a` 撞车（`multiple definition`）。修法 `gl_cv_func_working_mktime=yes`。
2. `--disable-xattr` 会连 capability 一起废掉；xattr 只要有 `linux/xattr.h` + `listxattr` 就能开，
   **不需要 libattr**，交叉环境可行。只关 `--disable-acl`（libacl 依赖），ACL 走 xattr 通道。

**实测**（2026-11-25 01:5x）：

- 合成往返（长名 / setuid / 硬链接 / FIFO / symlink / `user.*` / ACL / capability）全绿。
- 真实 `kubuntu` 产物：x86 zstd 与 qemu 下 aarch64 zstd 解压流 **sha256 相同**（2 299 258 880 B）。
- 真实 `kubuntu` 产物铺 3 GB ext4 回环盘（qemu 跑 payload 二进制 + `unpack.sh`）：
  **2242 MB / 101 514 条 / 34 s**（含 `zstd -t`）；`sudo` 4755、`/etc/shadow` 640 root:shadow、
  14 个 setuid、6 个 capability、journal ACL、`os-release` 符号链接全部正确。
- 400 MB 切片与 x86 tar 解包 `diff -r` 零差异。

⇒ 结论：安装引擎只需要**一个空的分区**和 payload 目录，宿主有什么都不影响。



### 10.4 三个镜像都已就位（2026-11-24 22:16）

| 产物 | 未压缩 | 压缩后 | 包数 | 来源 |
|:--|:--|:--|:--|:--|
| `debian-12-kde-plasma5-rootfs.tar.zst` | 5239 MB | 1856 MB | 1842 | 自建（debootstrap bookworm） |
| `kubuntu-24.04-plasma5-rootfs.tar.zst` | 2243 MB | 771 MB | 1146 | 自建（debootstrap noble + kubuntu-desktop） |
| `ubuntu-24.04.5-desktop-gnome-rootfs.tar.zst` | 5890 MB | 3169 MB | 1644 | 官方 preinstalled 镜像提取（`extract-official.sh`） |

三个都有 `.sha256` + `.json`（含 sha256 / 包数 / 未压缩体积 / 来源字节）。全部 `sha256sum -c` 通过。

**构建/提取耗时实测**
- Debian 12：约 35 min（qemu 下 1851 个 deb 下载 + 解包 + 配置）
- Kubuntu 24.04：约 2 h（含两次镜像换站重来）
- Ubuntu 官方提取：约 4 min（9.4 GB 解压 + 只读挂载 + tar.zst）

**版本核对（决定移植层能否直接套用）**
| | Debian 12 | Kubuntu 24.04 |
|:--|:--|:--|
| Plasma | 5.27.5 | 5.27.12 |
| KWin | 5.27.5 | 5.27.11 |
| PipeWire | 0.3.65 | 1.0.5 |
| WirePlumber | **0.4.13** | **0.4.17** |
| SDDM | 0.19.0 | 0.20.0 |
| 显示会话 | `plasmawayland.desktop` | `plasmawayland.desktop` |

两边都是 Plasma 5.27 + WirePlumber 0.4 ⇒ 我们的夜览 KCM、自动亮度、音频增益规则**不需要按发行版分叉**。
Kubuntu 的 PipeWire 是 1.0.x（Debian 是 0.3.65），音频链路要按 1.0 的配置语法验一遍。

**Kubuntu 用的是 `--no-install-recommends`**（否则 `kubuntu-desktop` 的推荐项会拉 firefox 中转包 → snapd，
snapd 的 postinst 在无 systemd 的 chroot 里必失败）。代价是体积只有 2243 MB、1146 个包：
桌面本体（plasma-desktop / kwin / sddm / powerdevil / plasma-nm / plasma-pa / xdg-desktop-portal-kde）、
konsole / dolphin / kate / ark / okular / kcalc / fonts-noto-cjk 都在，但**没有 firefox、libreoffice、游戏**。
这是有意的取舍，不是缺失。

**提取官方镜像时发现的两件事（installer 必须处理）**
1. 官方 raspi 镜像里带的是 **`linux-raspi` 内核 + `/boot/vmlinuz` + `/boot/firmware`（512 MB 的 vfat 分区内容）**，
   这些在 SM8250 上一行都跑不了。安装器应该提供「剥掉树莓派内核与固件」选项，能省 ~300–500 MB。
2. 镜像里已经有一个预置用户（`ubuntu`，密码 `ubuntu`）+ cloud-init 残留。安装器必须**重写用户**，
   否则首次启动就是个弱口令账户。

---

## 11. 包形态定稿：内核进包，固件不进包（2026-11-25 02:2x）

用户拍板：「干脆直接在包里面写好内核，软件只干装上、配置、用户、引导，再来个压缩打包。」
这个方向是对的，而且解决了一个既有痛点——**装完不再需要在目标机上编译**（`install.sh` 里 6 处就地编译的债）。

### 11.1 一个包长什么样

`dby-w09-pkg-<release>-<date>.tar.zst`（外层用刚做好的静态 `zstd`/`tar` 解，自举无依赖）：

| 路径 | 体积（实测） | 说明 | 能公开分发吗 |
|:--|--:|:--|:--|
| `manifest.json` | 几 KB | 条目表 + `release`/`vermagic` + sha256 | ✅ |
| `kernel/dby-w09.itb` | **33 MB** | kernel Image.gz + DTB + initramfs | ⚠️ 取决于里面有没有厂商固件（见 11.3） |
| `modules/7.2.10-dby-w09/` | **79 MB** | `modules_install` + `INSTALL_MOD_STRIP=1`，**1471 个 `.ko`**，`modules.dep` 已生成 | ✅（GPL 源码可给） |
| `userspace/` | ~2 MB | autobright / pen 桥 / sensord / mtp / slide-boost 等 | ✅ 自有 |
| `config/` | <1 MB | `/etc` 片段、modprobe.d、systemd unit、udev 规则、libcamera yaml | ✅ |
| `rootfs.tar.zst` | 771 MB–3.2 GB | 可选（模板路线）；不带 = 只注入 | ✅ 但见 11.4 |
| `tools/{zstd,tar}` | 2.9 MB | 见 §10.3 | ✅（BSD/GPL） |

**不带 rootfs 时整包约 115 MB**；带 Kubuntu 模板约 890 MB，带 Ubuntu GNOME 约 3.3 GB。

### 11.2 软件只留六个动词

`plan`（只读体检，就是现在的 `dby-doctor`）→ `unpack`（铺 rootfs，可跳过）→ `inject`（按 manifest 落盘）
→ `provision`（用户/密码/主机名/WiFi）→ `boot`（写 `misc` 32 B，SD p1 放 `.itb`）
→ **`pack`（新增：把一份 rootfs 目录或当前运行系统 + 内核 + 模块打成一个包）**。

`pack` 同时就是备份/迁移工具：把现在这台装好的系统倒出来，换张卡铺回去，不用重装。

### 11.3 固件是唯一真正的雷

`dist/firmware-pack/` 79 个文件，路径是 `lib/firmware/qcom/sm8250/huawei/dby-w09/`——
`adsp.b0x` / `slpi.b2x` / `venus.b0x` / `a650_zap.elf`，**华为签名分片**，从本机 `modem`/`vendor`
分区抽出来的。这些**没有再分发许可**，仓库只登记路径，不收录文件。

而且它现在**在 itb 里面**（29 MB 塞进 initramfs，因为 `qcom-venus` 0.6 s 就 probe，
那时 rootfs 还没挂上）。所以：

| 包的用途 | 做法 |
|:--|:--|
| **自用 / 本机重装** | 就现在这样，itb 里带固件，33 MB，最省事 |
| **给别人** | itb 只装内核+DTB+空 initramfs；装机时从**目标机自己**的 vendor 分区抽固件，再重打 initramfs |

后者需要设备侧有 `cpio` + `gzip`（toybox 有 gzip，cpio 要看具体版本），
或者把重打 initramfs 这一步做成「装完第一次启动时在 Linux 里做」——那时什么工具都有。
**这条第一版可以不做**：先只发脚本、不发成品包（沿用 §发布原则），成品包仅本机自用。

### 11.4 许可矩阵：哪些「不用问人」，哪些必须问

| 东西 | 许可 | 发二进制要紧不 | 要不要问人 |
|:--|:--|:--|:--|
| 我们自己的 C / sh / py（`dist/userspace/`、`dist/tools/`） | 自有 | 无所谓 | 不用 |
| Linux 内核 + 我们的补丁（补丁 0101–0118） | **GPL-2.0 only** | 发 itb 就要给**完整对应源码**：内核树 + `.config` + 补丁 + 构建命令 | 不用（照做即可） |
| `zstd` / `tar`（§10.3） | BSD-3 / GPL-3+ | 要给源码 | 不用（构建脚本即源码入口） |
| Debian / Ubuntu / Kubuntu rootfs | 各自自由许可 | 可以再分发 | **改过就要守 trademark**（见下） |
| **华为/高通厂商固件**（`huawei/dby-w09/*`） | 无 | **不能发** | 问了也不会给 ⇒ 只能「装机时从本机抽」 |
| svesnav 三仓（含**现在 recovery 里那份 U-Boot**） | **无 LICENSE** | 不能发 | **要发就得问**；不问的替代：从 upstream U-Boot 自己编 |
| CoWave-Fall | GPL-3.0，但声明禁止整仓合并 | 不能整仓并 | 要用得先问 |

所以「用的是自己弄的软件所以没问题」这句**只对三分之一**：

- 自己的代码——确实随便用。
- 内核——不是「自己的」，是 GPL-2.0，发二进制必须同时给源码（我们本来就有树+补丁，照做就行）。
- 固件——**是别人的，而且没有许可**，这才是真正的雷。
- rootfs——可以发，但**改了就别再叫 Ubuntu/Kubuntu**（Canonical 的商标政策：修改版不得使用其名称与 logo）。

**结论：不需要问人的情况** = 只发我们自己的代码 + 内核（含源码）+ 我们编的 U-Boot（源码一起给）
+ 原样未改的发行版 rootfs。**必须问或必须绕的** = ① 打包 svesnav 的 U-Boot / 三个仓的任何东西；
② 以 Ubuntu/Kubuntu 名义发修改过的镜像；③ 任何厂商固件。

---

## 12. P0 v0.1 落地（2026-11-25 03:3x）：清单是「采集」出来的，不是手写的

§11 定了包的形态，§8 的 P0 是「21 步 → manifest」。实现时换了个更稳的判据。

### 12.1 为什么不去解析 install.sh

先从 `install.sh` 抽一份"要装什么"的表看着最直接，实际有两个坑：

1. 它有 **77 处安装动作**，散在 `if [ -d … ]` / `if command -v gcc …` 的分支里，
   静态解析等于把 shell 解释器写一遍；
2. 更要命的是**手写清单会过期**。改一次 `install.sh` 清单不跟着改，装出来的系统缺文件，
   而症状是开机某个服务起不来 —— 报错里不会提"清单少了一条"。

于是判据换成 **「系统里有、`dpkg` 不认领的东西」**：`install.sh` 装的文件全落在
`/usr/local/*` 与 `/etc/` 下，那两处没有我们的软件包，`dpkg-query -S` 一问就空。
采集的对象是**装好的样子**，安装脚本怎么演进都不会让清单失真。

### 12.2 两个脚本

| 脚本 | 跑在哪 | 产出 |
|:--|:--|:--|
| `dist/pkg/mk-manifest.sh` | **目标机**（root） | `manifest.json` + `files/`：95 项 / 6.4 MB |
| `dist/pkg/dby-pack.sh` | 编译机 | `dby-w09-pkg-<ver>.tar.zst`：48 MB（展开 121 MB） |

第一次采集混进来 **149 条发行版单元的 enable 软链**（`systemctl enable pipewire` 之类，
dpkg 同样不认领）。规则定死：**软链一律丢弃**；`/etc/systemd` 下只留自己的 unit 与
drop-in 片段（按 `dby-*` / `matepad-*` / `loa-*` 前缀筛）。同时排掉每台机器独有的
运行期状态（`/etc/matepad/*-mac`、`autobright.conf`、`*.bak`）—— 那个必须 provision 现场生成，
打包带走等于把 A 机的 MAC 写到 B 机上。

### 12.3 manifest.json

```json
{ "format": 1, "release": "7.2.10-dby-w09", "vermagic": "7.2.10-dby-w09",
  "entries": [ {"path": "...", "type": "file", "mode": "755", "uid": 0, "gid": 0,
                "size": 74136, "role": "tool", "sha256": "..."} ],
  "units": ["matepad-autobright.service", "..."] }
```

`role` ∈ `unit / daemon / tool / config / data`，只用来决定装机时要不要额外动作。
**`release` 与 `vermagic` 必须和现场内核比对**：模块错配的症状是整块屏幕没有触摸
（`novatek-n9z` 不加载），报错里一个字都不会提。

### 12.4 包内容与验收

`kernel/dby-w09.itb` 33 MB + `modules/<rel>/` 81 MB（1471 个 `.ko`，`depmod` 已跑，
`build`/`source` 软链已删）+ `files/` 6.4 MB + `tools/` 2.9 MB + 清单/元数据。

验收（不需要平板）：解包后逐条比对 `files/` 与 `manifest.json` 的 sha256 与权限 ——
**95 条 0 处不符**；`SHA256SUMS` 覆盖全部文件。

**包里没有**：厂商固件（华为签名分片，不可再分发）；rootfs（第一版只做注入）。

### 12.5 dpkg 认领的包进不了清单 —— 有一类不能漏

采集判据是「dpkg 不认领」，所以 `apt` 装的包永远不在包里。这对大部分包是对的
（发行版自己会装回来），但有一类不行：**它们提供的是别的程序要用的东西，缺了不像缺包，
像硬件坏**。

目前实测到的一个：`libasound2-plugins`。ALSA 的 `default` / `pulse` 别名靠它，
没装时 `aplay -D default` 报 `Invalid argument`，wine、老播放器、任何不走 PipeWire
客户端的程序直接哑掉，而 KDE 自己的声音完全正常 —— 2026-11-25 之前它一直缺着，
自检全绿，直到查音频通路才撞见。

处理：`install.sh` 里加了一段**运行时依赖检查**（逐个 `dpkg-query -W -f='${Status}'`
判 `install ok installed`，缺则 `apt-get install --no-install-recommends`，
装不上只告警不中断）。装机的 `provision` 阶段要照做；离线装机就把 `.deb` 一起带上
（`libasound2-plugins` 73.7 kB，arm64 `1.2.7.1-1ubuntu5`）。

判据写死在这一处，新增同类依赖时改 `install.sh` 里那个 `for p in …` 列表即可。
**但 itb 里带着固件** ⇒ 这个包只能自用，对外分发要换空 initramfs 重打（§11.3）。

## 13. inject 落地（2026-11-25 04:1x）：97 文件 / 17 单元 / 1471 模块，0 处不符

`dist/pkg/dby-inject.sh`，四步：

1. **文件** —— entries 逐条落盘，落盘前先在**包里**验 sha256（包坏了要在动系统之前发现），
   落盘用 `install -m/-o/-g`。目标已有且字节与权限都一样就跳过（幂等）。
2. **单元** —— `systemctl --root=<rootfs> enable`，不手搓 wants 链接。
3. **模块** —— 整树替换 + `depmod -b <rootfs> <release>`。
4. **清单之外** —— 固件（包里故意没有）、`/etc/matepad/*-mac`（provision 生成）、
   `libasound2-plugins`（dpkg 认领 ⇒ 进不了清单），逐项报告。

`--release` 是版本闸门：默认取目标 `/lib/modules` 下的目录名，与 manifest 的 `release`
不符就**硬拒**（模块错配 = 整块屏幕没触摸，报错里一个字都不提）。

### 13.1 `units` ≠ `enable`，必须分开记

第一版把 `/etc/systemd` 下所有 `.service/.timer` 无差别写进 `units`，照着 enable 会多起 6 个：

| 单元 | 实际状态 |
|:--|:--|
| `dby-selfcheck.service` | static（只由 timer 触发） |
| `dby-watchdog.service` | disabled（同上） |
| `dby-once.service` | disabled |
| `dby-repair.service` | static |
| `dby-repair.timer` | disabled |
| `loa-tabletd.service` | 用户级，走 `user_links` |

所以 manifest 现在有三个数组：`units`（系统里有哪些）、`enable`（`systemctl is-enabled`
为 enabled 的 17 个）、`user_links`（用户级 wants 软链原样记录，inject 在目标里重建）。

### 13.2 验收：干净 Kubuntu rootfs，不碰平板

`kubuntu-24.04-plasma5-rootfs.tar.zst` 解到 4 GB loop ext4（7.4 秒 / 2242 MB），跑 inject：

> 下表的 97 / 17 是当时的数。当天夜里发现采集判据有洞（§14），修正后是 **107 / 19**，
> 这一节的结论（0 处不符、单元落位正确、幂等）在新数字下重测仍然成立。

| 项 | 结果 |
|:--|:--|
| 文件 | 97 条，sha256 + mode + uid/gid **0 处不符** |
| system 单元 | 17 个 `is-enabled` 全 enabled；两个 timer 落在 `timers.target.wants`，`matepad-autobright` 落在 `graphical.target.wants` |
| 不该启的 6 个 | 仍旧 static / disabled，没有多余软链 |
| 用户级 | `loa-tabletd.service` 软链重建正确 |
| 模块 | 1471 个 `.ko`，`modules.dep` 1471 行，`novatek-n9z.ko` 在表里 |
| 幂等 | 第二次跑：写入 0 / 已是最新 97 |

### 13.3 这轮验收顺手修掉的三个坑

- **`__pycache__/*.pyc` 进了清单** —— `/usr/local/bin/__pycache__/` 下一个 `.pyc`，
  dpkg 不认领 ⇒ 被采进包。skip 规则加 `*/__pycache__/*|*.pyc`。
- **`dby-pack.sh` 不能覆盖已有产物** —— `zstd -o` 遇到已存在的文件报
  `already exists` 并退出非零，但脚本继续往下走，最后一行还是"完成"。加 `-f`。
- **`--dry-run` 假报一片** —— 不落盘却用"目标里有没有这个 unit"判存在，必然全假。
  dry-run 分支移到存在性检查之前。

### 13.4 已经装好的机器要不要跑 inject

不用。这台平板的移植层是 `install.sh` 装的，inject 再跑只是重复劳动；唯一有价值的用法是
`--dry-run` 对账（97 项是否与当前系统一致）。**inject 的真正场景是换 rootfs / 换卡 / 换机器**：
新卡刷完 Kubuntu 后跑一次 inject + provision，就不需要在目标机上装 gcc/cmake 去跑 `install.sh`。

---

## 14. 采集判据的洞：「dpkg 认领就跳过」漏掉了我们改过的底座文件（2026-11-25 04:4x）

**怎么发现的**：查「还有哪些东西掉了自检检不出来」时顺手比对了一遍
`systemctl list-unit-files --state=enabled` 与 manifest 的 `enable`，发现
`hexagonrpcd-sdsp.service`、`matepad-sensord`、`matepad-tfa9874`、`matepad-volkeys`
这些明明在跑的服务，**包里一个都没有**。

**根因**：`mk-manifest.sh` 的判据是「`dpkg-query -S` 认领 ⇒ 不是移植层」。
但底座包 `matepad-dby-w09`（svesnav 的 apt 仓，1.38）里有 **9 个文件是我们后来改过的**：
`matepad-sensord`、`matepad-suspend`、`matepad-volkeys`、`matepad-camera`、
`matepad-chargeled-linux70`、两个单元、suspend 的 drop-in、`matepad-tfa9874`。
它们的内容早就不在包记录里了，却因为「dpkg 认领」被整批跳过。

**判据改法**：`dpkg -V <本地包>` 报 md5 不符的文件 = 我们的改动，照样进包。
本地包用 `matepad-*|dby-*|linux70-*|libcamera-matepad` 前缀识别，不去验证整套发行版
（几千个文件，慢且无意义）。

**顺带记下「包期望但系统没有」的文件**（新字段 `missing_from_system`）：
本机只有一条 `/etc/modules-load.d/matepad.conf`（内容 `qcom_pd_mapper`、
`snd_soc_spdif_tx`）。两个模块现在都没加载，也没有别的地方 modprobe 它们；
USB 角色切换在 11-18 的 OTG 实测里是正常的 ⇒ 判定为**本地偏离、无已知功能损失**，
不进包（它是底座的文件，重装底座会自己回来），只在 inject 末尾提示一句。

**修正后的数**：**107 条文件 / 26 个单元 / 19 个 enabled**。
新增进包的关键项：`matepad-sensord`（传感器方向）、`matepad-tfa9874`（扬声器功放）、
`matepad-volkeys`（截屏组合键）、`matepad-suspend` + suspend drop-in（休眠）、
`libcamera` 的 `soft_ipa_proxy` 与 `v4l2-compat.so`（**没有它摄像头直接不工作**）、
`ov13b10.yaml` / `hi846.yaml`（CCM 就在这两个文件里）。

这四个方向恰好是「掉了也看不出来」的重灾区：传感器不转屏、外放没声、截屏没反应、
摄像头打不开 —— 都能被解释成「本来就这样」。

## 15. provision 落地（2026-11-25 04:5x）

`dby-provision.sh`（POSIX sh，无 python），五步：机器身份 → 用户 → 硬件数据 →
网络标识 → 收尾。**输入全部来自目标机自己**，不联网、不要人工采集。

| 步 | 做什么 | 为什么要现场做 |
|:--|:--|:--|
| 1 | hostname、`/etc/hosts` 的 127.0.1.1；删 `machine-id` 与 ssh 主机密钥 | 复制出来的 rootfs 等于两台同身份机器 |
| 2 | 建 user（uid 1000）+ 可选密码（`usermod -R -p` 写 SHA-512 哈希） | 用户级单元装在 `home/<user>/.config` 下 |
| 3 | 派生传感器树 / 功放寄存器表 | 源是华为分片，不可再分发 |
| 4 | `wlan-mac` + `10-matepad-wlan.link`、`pen-mac` | 每台机器的地址不同 |
| 5 | 可选 `resize2fs`、写 stamp | |

**派生树的三层来源**（顺序不能反）：

1. **源 rootfs 上现成的派生树** —— 最完整。真机运行期还会往树里写标定：
   2026-11-25 实测现役树 **647** 个文件，persist 出厂快照只有 **371**，
   差的 276 个全是驱动运行时学到的 registry 条目。
2. `vendor/dsp` + `vendor/etc/sensors` + `odm/etc/sensors` —— 每次刷新，厂商配置不变。
3. `persist/sensors` —— **只在前两层都没有 registry 时**用来补出厂快照。

> 第一版只用了 persist + vendor，重建出来的树只有 371 个文件。判据是
> 「拿设备上现役的 647 个文件的 sha256 逐条比」，一眼就露了。

**验收**（干净 Kubuntu rootfs + 从平板抄来的 vendor/odm/persist 作源）：

- 派生树 **647 / 647**，路径集合完全一致；内容只有 1 个不同 ——
  `odm/sensors/config/tcs3408_i2c_0.json`：现役树里那份是 11-16 的旧拷贝，
  provision 取的是 `/odm` 里的原件（7227 B vs 5201 B）。**这是对的**。
- hostname `matepad`、`127.0.1.1 matepad`、`machine-id` 与 ssh 主机密钥已删
- 用户 1000 / `/bin/bash`，进 audio video input plugdev netdev bluetooth sudo 七组
- `.link` 与平板上的逐字节一致；`wlan-mac`、`pen-mac` 落位
- 幂等：`--force` 重跑全是「已是最新」（**tar 摘要判同源是错的**：暂存目录每次
  mtime 都新，会永远判不同源 ⇒ 改成「路径+类型+权限+内容」摘要，不看时间戳）
- `--dry-run` 全程不落盘

**两个踩到的坑**：
- `chpasswd -R` 走 PAM，跨 rootfs 直接 `Module is unknown` ⇒ 改 `openssl passwd -6`
  + `usermod -R -p`（不过 PAM）。
- hostname 别继承 rootfs 里的旧值：镜像的 `/etc/hostname` 往往还是编译机的名字
  （实测就是编译机的型号串 `ASUS-TUF-Gaming-A15...`），默认写 `matepad`。

## 16. boot 落地（2026-11-25 05:0x）

`dby-boot.sh`：只动 `misc` 前 4 KB 的 BCB `command` 字段。

| 动作 | 写入 | ABL 行为 |
|:--|:--|:--|
| `status` | 只读 | 打印 command 与推断的下一站 |
| `linux` | 先清零 4 KB，再写 `boot-recovery`（32 B 字段） | 启 recovery 分区 → U-Boot → ITB |
| `harmonyos` | 清零 4 KB | 启 boot 分区 → HarmonyOS |

- 写完**回读 32 字节比对**，不一致就报错退出（`misc` 写保护时会是这样）。
- 默认**不自动重启**：本机 Linux 里 `reboot` 会黑屏死住，安装器只提示关机再开机。
  `--reboot` / `--poweroff` 显式给。
- 验收：回环盘上三动作全过；真机 `misc = /dev/sda4`（2 MB），
  写前/写后 32 字节逐字节一致，回读校验通过。
- `boot` / `ramdisk` / `dtbo` 分区一个字节都不碰 —— 写坏 misc 最坏是进错系统，
  在鸿蒙侧清零就回来。

## 17. 现在的完整链路

```
包里自带：installer/{inject,provision,boot}.sh + tools/{zstd,tar,unpack.sh}
新卡：   解包 → dby-inject.sh → dby-provision.sh → dby-boot.sh linux → 关机再开机
```

**硬依赖：底座**。这个包是**覆盖层**，不是完整系统。触摸合成、hexagonrpc、
libcamera-matepad、maliit 键盘、sddm 钩子来自 svesnav 的 apt 仓
（`matepad-dby-w09`）。只铺覆盖层的话系统能进桌面，但触摸/声音/传感器全哑，
而且没有任何一处报错 —— 所以 `dby-inject.sh` 默认**硬拒**，
必须显式 `--allow-no-base` 才继续（loop rootfs 验收就是用这个开关）。

---

## 18. 固件：三档来源，且「空 initramfs」不能直接给别人（2026-11-25 05:0x）

§11.3 写的是「装机时从目标机 vendor 分区抽固件」。动手之前先在真机上把这件事
刨到底，结论比预想的硬。

> **⚠ 本节 §18.1 的结论是错的。** 当时只枚举了 `/sys/class/block/sda*`，而
> dsp / modem / bluetooth 三个分区在 **`sde*`** 上。正确事实、重写后的工具与
> 由此得到的「分发包不必带华为签名固件」的结论见 **§19.1**。§18.2 的三档划分
> 与 §18.3 的「空 initramfs 不能直接给别人」仍然成立。

### 18.1 实测：这台机器上根本没有 dsp / modem / bluetooth 分区（❌ 错，见 §19.1）

鸿蒙自己的 fstab 要这三个（`/vendor/dsp` ext4、`/vendor/firmware_mnt` vfat、
`/vendor/bt_firmware` vfat），但 **GPT 里一个都没有**（`/sys/class/block/sda*/uevent`
的 PARTNAME 全表：ssd/persist/nvme/misc/bsp_info/reserved1/oeminfo/bootfail_info/
rrecord/cache/frp/log/reserved3/eng_*/erecovery*/recovery*/ramdisk/*_vbmeta/
patch/kpatch/metadata/reserved2/fw_ufsdev/preas/preavs/super/version/preload/userdata）。
WiFi 版没有基带，所以 modem 分区被裁掉是合理的。

`/mnt/hm/vendor/firmware` 只有 **34 个文件 / 1.3 MB**：`a615/a620/a650_zap.*`、
`ipa_fws.*`、`ipa_uc.*`、`a650_gmu.bin`、`a650_sqe.fw`、`wlan/qca_cld/*.ini`、
`wigig.ini`、`ufs_emer_fw.bin`。全盘扫 `*.b0[0-9]|*.b1x|*.b2x`（PIL 分片的招牌）
只出 **17 个，全部在这一个目录里**。`find /mnt/hm -iname '*slpi*' / '*venus*' /
'*adsp*'` 更是一个文件都没有。

⇒ **adsp / slpi / venus 在这台设备上无处可得。** 我们那份 `dist/firmware-pack`
里它们只能来自最初那份预构建 rootfs，`firmware-manifest.tsv` 里早就标着
`unknown`（本机 vendor 分区不可追溯），现在这个判断被证实了。

唯一能对上的是 GPU zap：`a650_zap.{mdt,b00,b01,b02,elf}` 与鸿蒙 vendor 里的
**md5 逐个一致**（`b7ce7004…` / `bb06d08d…` / `259c76f5…` / `35273e41…` /
`69727537…`），`.mbn` 只是 `.elf` 的副本（鸿蒙侧没有，取 `.elf` 顶上）。

### 18.2 三档，写进 `dby-firmware.sh`

| 档 | 内容 | 来源 | 能不能发 |
|:--|:--|:--|:--|
| `vendor` | `a650_zap.*`（6 个，30 KB） | 目标机 `vendor/firmware` | 不能（华为签名），但**每台机器自己抽得到** |
| `linuxfw` | `ath11k/QCA6390/{amss,m3,board-2}`、`qca/{htbtfw20,htnv20}` | 发行版 linux-firmware | 能 |
| `selfonly` | `adsp`（音频 DSP）、`slpi`（传感器）、`venus`（硬解，两条路径） | **无来源** | — |

`dby-firmware.sh` 三个动词（POSIX sh，无依赖，rootfs/鸿蒙 busybox 都能跑）：

- `probe` —— 只读。没挂鸿蒙分区就借 `dby-hm-mount.sh` 只读挂一次，然后逐条打
  「可抽 / 在 / 无来源」，最后给汇总和后果。退出码：0 全齐 / 1 有缺。
- `extract [--dest DIR] [--from DIR] [--linuxfw] [--dry-run]` —— 落盘，
  跳过内容相同的，`.mbn` 自动回退 `.elf`，linuxfw 档保持相对路径（源是 `.zst`
  就落 `.zst`，内核 `CONFIG_FW_LOADER_COMPRESS_ZSTD=y` 直接吃）。
- `verify [--dest DIR]` —— 硬缺 / 只能自备分开报。

验收（真机）：`probe` 输出 15 条、vendor 档 6/6 可抽；`extract --linuxfw` →
「写入 11 / 已是最新 0 / 缺 4」（缺的 4 条全是 selfonly）；再跑一次「写入 0 /
已是最新 11」（幂等）；`verify --dest /tmp/fwtest` → 「在 11 / 硬缺 0 / 只能自备 4」；
现役 rootfs `verify` → 「在 15 / 硬缺 0 / 只能自备 0」rc=0。

### 18.3 坑：`--allow-empty` 打出来的 itb **不能直接给别人用**

`bash dby-mk-ramdisk.sh --allow-empty dby-w09-clean.itb` 实测：99 个条目 → 剩 10 个
（`init` / `bin/busybox` / `dev` / `proc` / `sys` / `lib` / `cache` / `reboot-bootloader`），
gzip 从 14 MB 降到 **1.25 MB**；重打 FIT 后 **33 706 099 → 20 593 351 字节（−13.1 MB）**，
`Image.gz` 与 `fdt.dtb` 和现役 itb **逐字节一致**
（`c4620e2e…` / `1fd0d819…`），差别只有 initramfs。

但是——`build/.config` 里 `ATH11K=y`、`VIDEO_QCOM_VENUS=y`、`DRM_MSM=y`、
`QCOM_Q6V5_PAS=y`，**全内建**。它们 0.6–1.4 s 就 probe，那时 rootfs 还没挂。
其中 `DRM_MSM` 要 `a650_zap` 才能起，**zap 缺失 = GPU 起不来 = 没屏**。
所以「空 initramfs」不是一个能用的分发形态，正确的做法是：

```
目标机（aarch64，有 cpio/gzip，没有 mkimage）
  1) ./dby-firmware.sh extract --dest /tmp/fw --linuxfw     # 抽 zap + linux-firmware
     ——缺 adsp/slpi/venus 也能开机，只是没硬解、DSP 相关降级
  2) 把 /tmp/fw 拼进 initramfs（cpio + gzip，本地就有）
任意 x86（有 u-boot-tools）
  3) bash dby-mk-ramdisk.sh --allow-empty <现役 itb>        # 拿干净底子
     bash dby-mk-fit.sh -k Image.gz -d fdt.dtb -r <新 ramdisk> -o out.itb
```

为此 `dby-pack.sh` 现在会：把 itb 里的 **`Image.gz` + `fdt.dtb` 拆出来放进
`kernel/`**；把 `dby-firmware.sh`、`dby-hm-mount.sh`、`dby-mk-ramdisk.sh`、
`dby-mk-fit.sh` 一起塞进 `installer/`；并且用 `dumpimage -p 2 | cpio -t | grep` 实判
itb 里有没有 `lib/firmware/qcom/sm8250/huawei`，写进 `META`：

```
itb_contains_firmware: yes|no|unknown
redistributable:       yes|no
raw_kernel_images:     yes|no
```

实测：现役 `dby-w09-clean.itb` → `yes`，新的 `dby-w09-nofw.itb` → `no`。

### 18.4 还没做的一件（下一步二选一）

设备侧没有 `mkimage`，所以上面第 3 步只能在 x86 上做。要在平板上闭环，两条路：

1. **静态 aarch64 `mkimage`**：`make HOSTCC=aarch64-linux-gnu-gcc tools-only` 现在
   卡在 `/usr/include/openssl/opensslconf.h`（`CONFIG_TOOLS_LIBCRYPTO=y`）；用
   `.config` 手关会被 `olddefconfig` 按 Kconfig 默认值重新打开 ⇒ 要么给 aarch64
   sysroot 备 openssl 头，要么改 `tools/Makefile` 强关。
2. **FIT 槽位补丁器**（纯 python，零依赖）：用 `mkimage -E` 打外部数据布局，
   预留 4–8 MB 尾部空位，装机时只改 `data-position` 处的内容 + `data-size` +
   header `totalsize` 三个大端整数，结构块完全不动。

第 2 条不依赖任何工具链，也不动 U-Boot 环境，风险最低；但要在真机上验一次
「改完还能 boot」（改坏的表现是 U-Boot 直接报 bad FIT，重新拷一份 itb 就回来）。

---

## 19. 分层与分发：照抄上游的「纯净底座 + 包」，内核归包不归 app（2026-11-25 06:xx）

用户的问题原文：「提供纯净包然后 app 改内核，还是直接 rootfs 改好内核？前者能随
release 的 app 更新更方便地更新 rootfs 的移植功能，后者更容易但后期不好更新。」
先把上游的做法刨到底，再回答。

### 19.1 更正 §18.1：固件全都在本机，只是不在一块设备上

分区不在 `sda*` 上。`ls /dev/disk/by-partlabel/` 一共 **75 个**（`cat /proc/partitions`
看得到 `sde`/`sdf` 两块）：

| 分区 | 设备 | 大小 / 类型 | 内容 |
|:--|:--|:--|:--|
| `modem` | `/dev/sde4` | 197 MB, vfat | `image/` 449 文件：`adsp.*`(20) `slpi.*`(22) `venus.*`(13)，还有 cdsp/antithef/cmnlib 等 PIL 分片 |
| `dsp` | `/dev/sde7` | 64 MB, ext4 | `adsp/`(36) `cdsp/` `sdsp/`，共 75 文件 25 MB —— 就是鸿蒙的 `/vendor/dsp`，DSP 侧动态模块 |
| `bluetooth` | `/dev/sde5` | 1 MB, vfat | `image/` 11 个：`htbtfw10/20.tlv`、`htnv10/20.bin` + 板型变体 |

现役 rootfs 与 `modem` 分区**逐个 md5 一致**：`adsp.mdt ae7f6ab8…`、
`venus.mdt 54908f95…`、`slpi.b00 e6f84049…`。⇒ 我们 rootfs 里的 adsp/slpi/venus
不是「来源不明的预构建 rootfs 残留」，就是装机 app 从 modem 分区拷进去的。

蓝牙固件有个坑：发行版 `qca/htbtfw20.tlv.zst` 解压后是 `109ce428…`，设备
`bluetooth` 分区里的是 `3dfec459…` —— **两个不同版本**。现役能跑的是发行版那份，
所以 `dby-firmware.sh` 默认仍用发行版，`--bt-device` 才换成设备侧。

`dby-firmware.sh` 按真实来源重写（POSIX sh，无依赖）：

- 三档：`zap`（鸿蒙 `/vendor/firmware`，6 个 30 KB）／`modem`（三组 PIL 分片，
  按 `.mdt` + `b*` 整组拷，目标目录可多个）／`linuxfw`（ath11k + qca 蓝牙）。
- 挂载自己管：临时挂 `modem`/`bluetooth` 只读，退出时卸掉；跨设备、跨目录都靠
  `/dev/disk/by-partlabel/`。
- 真机验收：`probe` → 单文件 11/11 可抽，四组全「可抽」（adsp 20 / slpi 22 /
  venus 13 × 2 个目标目录）；`extract --dest /tmp/fw2 --linuxfw` → **79 文件 /
  29 MB**，再跑「写入 0 / 已是最新 79」；`verify` → 在 15 / 缺 0，rc=0。
  29 MB 正好等于 itb 里那部分固件的体积，可以互相印证。
- 踩到的坑：`/mnt/hm` 卸载后会留下空目录，`[ -d /mnt/hm/vendor ]` 仍然为真 ⇒
  判定改成「目录里真的有没有 `a650_zap.*`」。

**结论：分发包里不需要带华为签名固件**，装机时在这台机器上抽 79 个文件即可。
§18.3 的「空 initramfs 不能直接发」仍然成立，但它是**启动链**的问题，不是固件
可得性的问题（见 §19.5 第 6 步）。

### 19.2 上游（svesnav）到底怎么做的

三仓分工，实测版本：底座 `matepad-dby-w09 1.38`，内核 `linux-image-dby-w09 7.0.14-7`。

| 仓库 | 角色 |
|:--|:--|
| `linux-dby-w09` | 内核 + DT + 启动包；`build_deb.sh` 打成 `linux-image-dby-w09` |
| `kubuntu-dby-w09` | 镜像构建 + 硬件服务 + apt 仓（`packaging/`） |
| `dby-w09-installer` | 鸿蒙 App：写卡、拷设备数据、设启动项（**不碰内核**） |

**镜像**（`image/build-image.sh`）：`debootstrap --arch=arm64 noble` → chroot 里装
`kubuntu-desktop` 等 → 关掉 snap → `mkfs.ext4 -L LINUX70ROOT -O ^orphan_file`（因为
鸿蒙的 4.19 内核不认新特性）→ shrink 到内容 +2 GiB → `xz -9`。产物是 `.img.xz`
加一份 `.packages`（dpkg 全量清单）。**镜像里没有内核 itb、没有华为文件**。

**装机 App**：写镜像 → `resize2fs` 铺满卡 → 按 `device-files/manifest.txt`（3746 行）
和 `firmware.txt`（64 行）从平板拷设备文件与固件 → 存一份 stock 启动镜像到
`/usr/local/share/matepad/harmonyos-images` → 建账号 → 写 BCB。

**内核**是普通 deb，`postinst` 跑 `/usr/sbin/matepad-kernel-install --auto`：

- 包内 `/usr/lib/modules/<release>/` + `/usr/lib/matepad/linux-boot/{Image.gz,
  sm8250-huawei-dby-w09.dtb, dtbo.img, ramdisk-payload.img, cmdline.txt, SHA256SUMS}`。
- 现场从 **stock `boot.img`（Android boot header v2）** 重拼：换 kernel、换 DTB
  （并把 `/etc/matepad/bt-mac` 的地址写进 DT 的 `local-bd-address`）、换 cmdline，
  ramdisk 分区用 payload 覆盖但**保留 AVB footer**，dtbo 直接写。
- 每步 sha256 校验 + 写前备份到 `/var/lib/matepad/boot-backup` + 写后回读校验。
- 守卫：`systemd-detect-virt -r/-c`（chroot/容器）、`/proc/device-tree/model` 必须含
  `DBY-W09`、根必须是 `/dev/mmcblk*`（SD 卡），否则 `--auto` 静默跳过。
- 所以 `apt upgrade` 就能换内核，用户不用重刷卡。

**硬件支持**：`matepad-dby-w09` deb，版本 `1.<本仓 commit 数>`，150 路径 / 19 units，
`conffiles` 由 `find etc -type f` 生成，`postinst` 用 `deb-systemd-helper`（只在新装时
enable，用户 disable 过的不覆盖），`matepad-modem-firmware` 在升级后补新增固件。
另有 `matepad-hexagonrpc` / `libcamera-matepad` / 打了补丁的 `bluez` / `qtwayland`，
版本按**各自源码的 commit 数**算，只有源变了才重编。

**apt 仓**：GitHub release 的 `apt` tag，`matepad.sources` 指过去，`Signed-By` 单独
keyring，`matepad.pref` 压住 bluez/qtwayland。CI：`image.yml` 打 tag 出镜像，
`packages.yml` 手跑，先下载已发布的 `Packages` 索引，只编没发布过的版本。

⇒ **上游的 App 从头到尾不写内核**。App 只做一次性的「写卡 + 拷设备数据 + 设启动项」；
内核与硬件支持走 apt。这一点直接回答了用户的问题：不存在「app 改内核」这一档，
真正的选项是「内核归 deb」还是「内核烤进镜像」。

### 19.3 我们跟他们的差距，比想象的小

| 能力 | 上游 | 我们 |
|:--|:--|:--|
| 移植层内容 | 150 路径 | **107 项 / 26 units / 19 enabled**（与底座重叠只有 **9** 个：8 个是我们替换的二进制与单元，其余 98 项是新增） |
| 落盘 + enable | deb + `deb-systemd-helper` | `dby-inject.sh`（已有等价逻辑，含 dry-run/幂等/模块整树替换） |
| 身份/用户/硬件数据 | 装机 App + 首启 `matepad-device-setup` | `dby-provision.sh`（派生树 647/647 已验收） |
| 启动切换 | 写 BCB | `dby-boot.sh`（misc 前 4 KB，已验收） |
| 安全网 | 备份 + 回读 + sha256 | `dby-rollback` 快照 + `dby-boot-marker` 90 s 标记（比他们多） |
| 自检 | 无 | `dby-selfcheck` 68 项 + `dby-watchdog` 周期复查（比他们多） |

而且我们的引导比他们**简单一档**：他们是 Android boot image + AVB + dtbo 三分区重拼，
我们是 ext4 上一个 FIT 文件（`extlinux.conf` 里 `KERNEL /dby-w09-kubuntu.itb`）。
内核 deb 的 `postinst` 只要「写新文件 → 校验 → 存快照 → rename」，20 行够。

### 19.4 定案：A（纯净底座 + 分层包），内核归包，不归 App

四层，边界清楚：

| 层 | 内容 | 谁装 | 怎么更新 |
|:--|:--|:--|:--|
| **L0 底座** | stock Kubuntu 24.04 + 上游 `matepad-dby-w09` 系包（触摸/音频/传感器/maliit/libcamera） | 镜像（debootstrap） | `apt` |
| **L1 内核** | 我们编的 7.2.10：`/usr/lib/modules/7.2.10-dby-w09` + 预打好的 FIT | `linux-image-dby-w09-dby.deb` | `apt`，`postinst` 原子换 itb + 存快照 |
| **L2 增量** | 107 项 + 19 units（笔桥/合成器/MTP/DP/自检/看门狗…） | `dby-w09-extra.deb` | `apt` |
| **L3 设备数据** | 固件 79 个/29 MB、sensor 树、喇叭表、WiFi MAC、笔/BT 地址 | 首启 `dby-device-setup.service` | 每次开机体检，缺则补 |

为什么不是 B（把内核烤进镜像）：

1. 内核修一次 = 16 GB 镜像重刷 + 装机 App 重发。我们历史上每次内核更新都伴随
   「release 名变了 ⇒ 模块目录变了 ⇒ `novatek-n9z` 不加载 ⇒ 整屏没触摸」这类事故，
   烤进镜像等于把每次修复都叠一次黑屏风险。
2. 镜像 16 GB 走 1 Mbps 上行（本机网络画像）= 一天多，根本发不动；deb 只有 30 MB。
3. 上游已经用 1.38 / 7.0.14-7 证明「纯净镜像 + apt 补丁」能长期维护，没有理由退回。

为什么不能让 App 管内核：App 在鸿蒙里跑，发版周期以周计，且要重写卡；`apt` 一天能
迭代十次。App 该做的只有三件：写卡、拷设备数据、设 BCB。

### 19.5 分阶段（每步都能停，前一步不依赖后一步）

1. **manifest → deb 发射器**（✅ 已落地，§22）：`pkg/mk-deb.sh`，从 `manifest.json` 生成
   `DEBIAN/{control,postinst,conffiles,triggers}` + data，产出 `dby-w09-extra_<ver>.deb`。
   `postinst` 用 `deb-systemd-helper`（保留用户 disable）。`dby-inject.sh` 保留为
   「没有 apt 的环境」的 fallback，两者共用同一份 manifest，绝不复制清单。
   ~~10 个重叠路径写 `Replaces: matepad-dby-w09` + `Conflicts`~~ —— **这条是错的**，
   见 §22.1：Replaces 能让包装上，但底座一升级 dpkg 就把文件抢回去，我们的改动
   静默消失。正解是 override 目录 + file trigger。
2. **内核包**：`pkg/mk-kernel-deb.sh`（模块 + `Image.gz` + `fdt.dtb` + initramfs →
   在 x86 侧打 FIT）→ `postinst`：写 `.new` → sha256 → `dby-rollback --save` →
   `mv` 原子替换 → 回读校验；失败保留旧 itb 并把 extlinux 回退。
   `Pre-Depends`/顺序红线：**先铺模块、后换 itb**，且换之前必须确认
   `/lib/modules/<release>/modules.dep` 存在（上游就是卡在这一条）。
3. **首启 setup**（✅ 已落地，§24）：`dby-device-setup` + `dby-device-setup.service`，
   串起 `dby-firmware verify/extract` 与 `dby-provision --hardware-only`，从 `modem`/
   `bluetooth` 分区抽固件、生成 sensor 树与喇叭表、写 MAC，全部幂等，缺一不报错只降级。
   **踩了一个坑**：`-d` 对空挂载点也成立，把树里 `dsp/` 清空过 9 个文件（§24.3）。
4. **本地 apt 仓**（✅ 已落地，§25）：`dby-repo.sh` —— `/opt/dby/repo` 建成 flat 仓
   （`Packages`/`Packages.gz`/`Release`/`InRelease`，索引自算、默认签名），
   `add`/`scan`/`list`/`verify`/`prune`/`source` 六个子命令。`file://` 直接装，
   不对外发布也能用；升级是一条 `apt upgrade`，回退是 `apt install --allow-downgrades
   包=旧版本`。
5. **纯净镜像**（✅ 已落地，§26）：没有走 `debootstrap`（慢、且要自己处理桌面 meta
   包的 postinst），改用 `rootfs-src/images/` 里由**官方源**构建的 rootfs 底片 +
   `mk-cardimg.sh`：chroot 里先 `apt install` L0 底座、再 `dpkg -i` L1 内核 + L2 移植层。
   L0 的数据来源不是 GitHub 直连，而是 `mk-mirror-svesnav.sh` 抓下来并**验签**的本地
   flat 仓（`--apt-base`）。产出 `rel3.img`：6.0 GB 逻辑 / 3.3 GB 实占，底座 1.39、1471
   个 `.ko`、`dpkg -V` 干净。**只差真机首启验收**。
6. **对外分发（可选，最后做）**：把 itb 里的固件剥掉。两条路：
   ① extlinux 三文件启动（`LINUX` + `INITRD` + `FDT`；U-Boot 2026.10 的
   `boot/pxe_utils.c` 确实支持 `initrd`/`fdt`），initramfs 现场用 `cpio` 拼，
   设备上就有 `cpio`/`gzip`；② 交叉编静态 `mkimage`（差 aarch64 的 openssl 头）。
   ①不动工具链，但要先在真机上验一次「能起」。

### 19.6 红线与未决

- 上游三仓没有单独的 LICENSE 文件；本仓库只引用结论，不整仓合并。
- 固件抽取依赖 `modem`/`bluetooth` 分区存在；换机型（有基带版）分区名可能不同，
  `dby-firmware.sh` 找不到时应**降级**（无硬解、DSP 卸载失效）而不是报错停装。
- 首启 setup 必须能「什么都不做也开机」：固件缺 = 没 GPU 没屏，所以 L1 的 itb
  在「自用包」阶段仍带固件；只有对外分发时才走 19.5 第 6 步。

---

## 20. 更新与「个人文件不能丢」：不提供重刷路径，改提供三级安全网（2026-11-25 05:xx）

用户的原问题：「已经用了我们这个版本的用户，后续收到新版 release app，但他的 Linux
已经用着了、有个人文件。我们要不要提供压缩打包备份 + 重新刷写更新的方式？不改变他的
个人文件，但把移植功能也给他更新，然后还能再装回去用。」

### 20.1 结论：不做「备份 → 重刷 → 恢复」这条标准路径

不是因为难做（下面两个工具一下午就落地了），而是因为**它解决的问题在正确的架构下不存在**，
而它引入的风险是这套方案里最大的一档。三个具体理由：

**① 重刷是唯一会全损的操作，而它换来的只是「换了个移植层」**

重新写卡 = 抹掉一个 470 GB 的分区。中间任何一步错了（写卡错位、断电、镜像与机型不匹配、
写完忘了 `resize2fs`）都是全损，而收益是「/usr/local 下 107 个文件换成了新版」——
这件事 `dby-inject.sh` 原地覆盖就能做到（幂等、dry-run、整树替换模块，已验收）。

**② 我们自己的历史证明「每次大动都伴随一次黑屏」**

`release 名变 ⇒ /lib/modules/<release> 变 ⇒ novatek-n9z 不加载 ⇒ 整屏没触摸`——这类事故
出过不止一次。重刷把「内核 + 模块 + 服务 + 配置」整套一起换，出了问题连对照都没有。
分层更新的价值就在这里：一次只动一层，坏了知道是哪层。

**③ 用户数据比想象的小得多，但「装回去能跑」的难点不在体积**

实测（2026-11-25，现役机器）：

| 项目 | 体积 | 备注 |
|:--|:--|:--|
| `/home`（含缓存） | 97 MB | `.cache` 占 67 MB，不该备份 |
| `/home`（排缓存后） | **8.9 MB**（压缩后） | 494 个文件 |
| `/etc` | 8.9 MB / 1243 文件 | 我们的 conffile 81 个 |
| `/var/lib/bluetooth` | 2.6 MB / 19 文件 | **笔的配对密钥** |
| `/etc/matepad` | 6 个文件 | bt-mac / wlan-mac / pen-mac / charge / autobright |
| `/root` | 1.8 GB | **全是开发期调试产物**，跟用户无关 |
| `/var/lib/dby/snapshots` | 227 MB | itb 快照，可重建 |
| 手动装的包 | **209 个** | `apt-mark showmanual` |

⇒ 真正的用户数据 **不到 10 MB**。但「装回去还能用」的难点是那 209 个包和笔的 LTK：
只把文件拷回去，用户会得到一个「桌面能用但什么都没装、笔点不动」的系统。
所以备份工具的价值在**清单**，不在打包。

### 20.2 真正该给的是什么：三级安全网，各管一件事

| 级别 | 手段 | 防什么 | 代价 |
|:--|:--|:--|:--|
| 一级 | **A/B 槽位**（已落地，见 §21） | 内核/移植层更新失败 | 两个 extra itb（66 MB）+ 一次 U-Boot 刷写 |
| 二级 | `dby-backup.sh` / `dby-restore.sh` | 卡坏、误删、手贱改坏、换卡迁移 | 10 MB，几秒 |
| 三级 | **换卡而不是重刷**（流程，无需工具） | 底座跨大版本 | 一张新卡；旧卡原封不动就是回滚点 |

关键区别：**一、二级与「更新」完全解耦**。日常更新走 apt/inject（原地、幂等），根本不该
触发备份；备份是为了「这台机器没了」，不是为了「我要升级」。

### 20.3 `dby-backup.sh`：分五组，按语义而不是按目录

| 组 | 内容 | 恢复策略 |
|:--|:--|:--|
| `home` | `/home/*`（排 `.cache`/Trash/thumbnails/baloo）、`/root` 白名单（`.ssh`/`.bash_history`/rc 文件） | 覆盖，目标独有的新文件保留 |
| `device` | `/etc/matepad`、`/var/lib/bluetooth`、`/var/lib/matepad` | **必须覆盖**：每台机器唯一，换成别人的标定等于换了个面板 |
| `state` | `/var/lib/dby`（排 snapshots） | 默认不恢复（快照索引跟目标对不上），`--state` 才做 |
| `etc` | `/etc` 全量 | **默认不恢复**（新版系统的 /etc 更适配），`--etc` 才做 |
| `lists` | `apt-mark showmanual`、`dpkg --get-selections`、版本表、BT 配对摘要、system-info | 随包带走，恢复时用来装软件 |

★ **不进包**：`/usr/local/sbin|libexec`（我们的代码，新版系统自带）、
`/usr/local/share/matepad/harmonyos-images`（123 MB stock 鸿蒙 boot 镜像，首启会自己存）、
`root/dby-recovery-orig.img`（96 MB 救砖镜像，`--with-device-images` 才收）。

实测：**8.9 MB / 3214 条**，含 `dby-backup-meta/` 下 8 份清单；第二次跑幂等。

### 20.4 `dby-restore.sh`：默认只演算，`--apply` 才动

- 先校验 `sha256`（读同目录 `.txt`），再解到 `/var/tmp` **暂存**，不直接往根上解。
- 逐组报告「新增 / 覆盖 / 相同」，默认不写。`--apply` 时**先自动 `dby-backup` 一份当前状态**。
- `--root DIR` 可恢复到别处 —— 没有这个开关就只能拿现役系统赌，实测所有验收都靠它。
- `--only PATH` 文件级前缀，用于「只捞回 `/etc/matepad` 或某一个文件」。
- 结束打印后续必做项：装回 209 个包的命令、uid 核对、笔配对确认、WiFi 凭据说明。

真机验收（`--root` 到空目录）：

| 场景 | 结果 |
|:--|:--|
| 现役系统干跑 | 0 新增 / 0 覆盖 / 1769 相同（正确：备份就是当前系统） |
| 空目录 `--apply` | 527（home 494 + root 4 + 标定 6 + bt 19 + matepad 4），0 失败 |
| 空目录 `--apply --etc` | 1764，0 失败 |
| `--only /etc/matepad` | 6 个标定文件（bt-mac / wlan-mac / pen-mac / charge / autobright / 其 bak） |
| `--only /home/<user>/.bashrc` | 1 个 |
| 目标已有不同内容 | 覆盖 1，内容与源逐字节一致 |
| 重复 `--apply` | 0 新增 / 0 覆盖（幂等） |
| 内容与属主 | `.bashrc` 1000:1000 一致；`bt-mac` 0:0 一致 |

### 20.5 ~~一步之遥：A/B 槽位~~ ★ 这一节的原方案是错的，见 §21

> **2026-11-25 更正**：下面这套「用 extlinux 的多个 LABEL + DEFAULT 做 A/B」**不成立**，
> 因为我们的 U-Boot **根本不读 `/boot/extlinux/extlinux.conf`**。真正的启动命令是
> `board/dby-w09.env` 里的 `boot_linux=ext4load mmc 0:1 ${fit_addr} /dby-w09-kubuntu.itb`，
> 路径写死、命令行走 env 的 `bootargs`。证据：`/proc/cmdline` 与 env 的 `bootargs`
> **逐字一致**（含 `rdinit=/init`、`fbcon=`），而 extlinux 的 `APPEND` 里这两项都没有。
> 实际落地的 A/B 方案见 §21（改写 U-Boot 环境 + 三个固定文件名 + `dby-slot`）。
> 保留下面这段原文只为记录当时的判断路径。

当时以为可以这样（推演，未落地）：

```
DEFAULT kubuntu-a
LABEL kubuntu-a
    KERNEL /dby-w09-kubuntu-a.itb
LABEL kubuntu-b
    KERNEL /dby-w09-kubuntu-b.itb
```

```
DEFAULT kubuntu-a
LABEL kubuntu-a
    KERNEL /dby-w09-kubuntu-a.itb
LABEL kubuntu-b
    KERNEL /dby-w09-kubuntu-b.itb
```

更新时写**非活动槽**（33 MB，卡上剩 435 GB），重启试；起不来在 bootmenu 里选回旧槽，
起来后改 `DEFAULT`。**全程不碰 `/home`，也不需要任何备份** —— 这是「不改变个人文件但更新
移植功能」的正解，比压缩打包重刷安全一个数量级。

`dby-rollback.sh` 已经是它的雏形（有 itb 快照索引 + good/testing 状态 + `--auto`），
下一步是让它直接管两个槽位，而不是在 `/var/lib/dby/snapshots` 里存一堆 20 MB 副本。

### 20.6 抓到的四个 bug（全是「静默失败」类）

1. **清单没进包**：`dby-backup-meta` 在暂存目录，而 tar 用 `-C /` —— 报
   `No such file or directory`，包里有 3214 个文件却一个清单都没有，恢复时无法装软件。
   被我自己的「可容忍错误」过滤器放过。改成先打未压缩 → `tar -r` 追加 → 压缩，且追加失败硬 die。
2. **`--list` 体积骗人**：用 `du` 报 1.8 GB（`/root` 全是调试 img），实际 8.9 MB。
   改成用同一组排除参数实测一遍。
3. **跳过的组照样恢复**：统计阶段无条件写 PLAN、执行阶段无条件读，`/etc` 标着「跳过」
   却写进去 1243 个文件 —— 新系统上恢复旧 /etc 等于把所有服务打回旧版本。改成 PLAN 带启用标志。
4. **`for f in $files` 按空白分词**：`/home` 里真有带空格的文件名，一拆成三个不存在的路径，
   干跑显示「新增 417」全是假象。改成 `while IFS= read -r`。
   另外 `--only` 因为「逻辑路径 vs 落盘路径」混用，在 `--root` 下永远「恢复 0 个」。

共同点：**四个都不会报错，只会给出看起来正常的数字**。所以这类工具必须有 `--root` 空目录
演练这条验收路径，光看「跑通了」不算。

---

## 21. A/B 槽位落地：改 U-Boot 环境，不是改 extlinux（2026-11-25 05:1x）

### 21.1 先纠一个会误导所有人的前提

做之前以为「A/B = extlinux 里写两个 LABEL，改 DEFAULT 就行」（§20.5）。实测推翻：

```
# 设备上 /boot/extlinux/extlinux.conf 的 APPEND 是
#   console=ttyMSM0,115200n8 earlycon=... root=/dev/mmcblk0p1 rootwait rw ...
# 设备上 /proc/cmdline 是
clk_ignore_unused pd_ignore_unused console=tty0 fbcon=font:TER16x32 loglevel=7 \
  ignore_loglevel panic=10 rdinit=/init
```

两者**没有一个字相同**，而 `/proc/cmdline` 与 `board/dby-w09.env` 的 `bootargs`
逐字一致，并带 `rdinit=/init`（extlinux 里根本没有）。再看 env：

```
boot_linux=ext4load mmc 0:1 ${fit_addr} /dby-w09-kubuntu.itb && bootm ${fit_addr}
bootcmd=run menucmd
menucmd=bootmenu
```

⇒ **`extlinux.conf` 从来没被读过**，它是个装饰文件。`sysboot` 需要
`CONFIG_CMD_SYSBOOT`，而我们的 defconfig 里没有（`CONFIG_CMD_PXE=y` 不等于有
`sysboot`，2026.10 已经把它拆成独立符号）。`CONFIG_ENV_IS_NOWHERE=y` 又意味着
env 编译进二进制、`saveenv` 存不住 —— 要改启动行为只能改 env 源码 + 重编 + 刷 recovery。

**连带发现（真 bug）**：`dby-safe-mode` 的持久化一直是空转。它写的是 extlinux 的
`APPEND`，而真正让它「生效」的是同一段代码里那句 `systemctl set-default
multi-user.target`（一直在起作用，把 bug 盖住了）。已重写：只留 set-default，
删掉 extlinux / 种子文件那些死代码。种子文件 `/boot/dby-seed/seed.conf` 同样没人读。

### 21.2 设计：三个固定文件名 + 一个 TSV + U-Boot 菜单

| 文件 | 角色 |
|:--|:--|
| `/dby-w09-kubuntu.itb` | **主路径**，U-Boot 的 `boot_main` 读它 |
| `/dby-w09-kubuntu-a.itb` | 槽 A（U-Boot 兜底 + 菜单直接用） |
| `/dby-w09-kubuntu-b.itb` | 槽 B（菜单直接用） |
| `/var/lib/dby/slots.tsv` | 记录：槽 / md5 / 内核 / 状态(testing\|good) / 时间 |

要点：**U-Boot 侧只认路径，不读任何用户态状态文件**。所以哪怕 `/var` 或整个文件
系统被改坏到起不来，菜单里那两个入口照样能启动 —— 这是它比 `dby-rollback` 快照库
强的地方（快照要靠跑起来的 `dby-rollback` 才能取）。

U-Boot 环境改动（`board/dby-w09.env`，`boot.sh` 会装进源码树再编）：

```
boot_main=ext4load mmc 0:1 ${fit_addr} /dby-w09-kubuntu.itb && bootm ${fit_addr}
boot_a=ext4load mmc 0:1 ${fit_addr} /dby-w09-kubuntu-a.itb && bootm ${fit_addr}
boot_b=ext4load mmc 0:1 ${fit_addr} /dby-w09-kubuntu-b.itb && bootm ${fit_addr}
boot_linux=run boot_main || run boot_a
bootmenu_4=Boot Linux slot A (rescue)=run boot_a
bootmenu_5=Boot Linux slot B (rescue)=run boot_b
```

为什么拆成 `run x || run y` 而不是一行 `A && B || C && D`：后者要靠「`&&`/`||`
同优先级、左结合」才正确短路，读代码的人看不出会不会退到 C。原来那行里的兜底分支
是上游留的 `mmc 1:1`（本机只有一个 mmc 控制器，永远走不通）—— 等于从来没有兜底。

菜单编号 **0–3 一个都没动**（Linux / HarmonyOS / fastboot / Reset），只追加 4、5。
动编号等于让用户记的口诀失效，而这几项是救砖时唯一记得住的东西。

### 21.3 切换为什么是「复制 + 原子 rename」

```
写 .new → sync → 比 size + md5 → rename(2) 覆盖目标 → sync
```

任何时刻 `/dby-w09-kubuntu.itb` 都是一个**完整**镜像。覆盖写有一个「写了一半」的
窗口，那个窗口里机器是砖；rename 在同一个 ext4 目录内是原子的。代价：每次切换多写
33 MB（1–3 秒）。硬链接方案（`ln -f` + rename）也能做到零拷贝，但那要求 U-Boot 的
`ext4load` 能读 `i_nlink>1` 的文件 —— 结构上没问题，可**没有实测过就不放在启动路径上**。

`dby-slot` 的命令集（POSIX sh，无依赖，rootfs 里直接跑）：

| 命令 | 作用 |
|:--|:--|
| `status` | 三个文件的 md5 + slots.tsv + 救援提示 |
| `update <itb>` | 写非活动槽 → 校验 → 切成主路径 → 标 testing（更新就用这条） |
| `stage <itb> [a\|b]` | 只写槽，不切换 |
| `activate a\|b\|other` | 切到指定槽 |
| `rollback` | 切回另一个槽 |
| `verify` | magic（`d00dfeed`）+ total_size 与文件长度一致 + md5 |
| `mark-good` | 由 `dby-boot-marker` 在开机 90 s 后调用 |

`fit_check` 是两道判据：FIT 头 4 字节 `d00dfeed`，**以及**第 5–8 字节的大端
total_size 必须等于文件长度。只查 magic 不够 —— 截断的 FIT 头部仍然合法，bootm
会在解压阶段才炸，那时已经进了重启循环。

### 21.4 怎么证明「兜底真的会兜」

这是本轮最关键的一步，也是唯一能让「我以为」变成「实测」的办法。

**难点**：两个槽内容相同的话，无论从哪条路径起来都分不出来。U-Boot 的 console
我们抓不到（没有串口回读），内核日志里也没有它的输出。

**判据**：FIT 的**配置节点名**会以 `u-boot,bootconf` 写进 `/chosen`
（`boot/image-fdt.c:671`），而这个节点在 Linux 里可读：
`/proc/device-tree/chosen/u-boot,bootconf`。所以给测试镜像换个配置名就行。
为此给 `dby-mk-fit.sh` 加了 `-c <confname>`。

实测过程：

```
1) 用现役 itb 拆出 Image.gz/fdt.dtb/ramdisk.gz，用 -c confA 重打一版
   → Default Configuration: 'confA'（33 706 079 B）
2) dby-slot stage slot-a.itb a        # A 槽 = confA 版
3) mv /dby-w09-kubuntu.itb /dby-w09-kubuntu.itb.hold    # 主路径消失
4) systemctl poweroff → 按电源键
```

结果（开机后立即读）：

```
u-boot,bootconf : confA           ← 确实是 A 槽那份镜像起的
/dby-w09-kubuntu.itb : 不存在      ← 主路径确实失败了
uname -r : 7.2.10-dby-w09
/proc/cmdline : 与改动前逐字一致
```

⇒ 三件事一次证完：①刷进去的新 U-Boot 在跑；②`run boot_main || run boot_a` 真的
会短路到 A；③槽文件 U-Boot 读得动（30 秒内起完，和平时一样快）。

**仍未实测的一处**：菜单里「按住音量上加电」这个**交互**没人按过。但菜单项的
命令体就是 `run boot_a` / `run boot_b`，而 `run boot_a` 已经在兜底路径里执行成功
（上面那次启动就是它）—— 所以没验的只剩 bootmenu 的渲染与按键，不是启动命令本身。

### 21.5 集成改动

| 文件 | 改动 |
|:--|:--|
| `uboot/board/dby-w09.env` | `boot_main/a/b` + `boot_linux` 兜底 + `bootmenu_4/5` |
| `uboot/dby-recovery.sh` | 新增 `restore-prev`；`flash` 前**自动留底**当前分区 |
| `dist/units/dby-slot.sh` | 新工具（见 21.3） |
| `dist/units/dby-apply-kernel.sh` | 第 5 步改为 `dby-slot update`；「重启」改成 `systemctl poweroff`（原来直接调 `reboot`，而本机 `reboot` 黑屏死住） |
| `dist/units/dby-boot-marker.sh` | 末尾调 `dby-slot mark-good`（90 s 后把 testing 变 good） |
| `dist/units/dby-safe-mode.sh` | 重写：删掉无效的 extlinux 写入，只留 `set-default` |
| `dist/dby-mk-fit.sh` | 加 `-c <confname>`（测试判据用，正常打包仍是 `conf`） |

`dby-recovery.sh` 的留底是有意做成「只在缺文件时拷一次」：于是
`restore-prev` 永远指向**上一个能启动的 U-Boot**，而不是被下一次刷写顶掉。
刷之前不先留底，换了新 U-Boot 起不来就只能靠 fastboot 手刷原厂镜像（`restore`），
那等于把「我们自己那版 U-Boot」丢掉。

### 21.6 红线

- recovery 分区 **96 MiB**，`pack.sh` 会拒收比 base 大的镜像；新 U-Boot 26 MiB，余量充足。
- `pack.sh` 必须用**本机当前**的 recovery 分区做 base（里面的 ramdisk/dtb/recovery_dtbo
  是厂商文件，造不出来也不该分发），换台机器要重新取。
- U-Boot 是 GPL-2.0+，跟内核仓（GPL-2.0 only）不同仓；`~/src/k72/uboot` 没有 remote，
  发布包里只带 itb + `dby-slot`，不带 U-Boot 源码树。
- **兜底救不了「内核起来后挂住」**。那种情况只能靠菜单选槽，所以 `bootmenu_4/5`
  必须一直存在、两个槽文件必须一直可读 —— `dby-slot verify` 里那条「A 槽缺失就报警」
  就是为这个。

---

## 22. 移植层打成 deb：override + file trigger，不是 Replaces（2026-11-25 05:3x）

`pkg/mk-deb.sh`，输入是 `mk-manifest.sh` 的产出，输出
`dby-w09-extra_7.2.10-dby-w09_arm64.deb`（824 KB，装出来 6.9 MB / 111 项）。
这是 §19.5 的第 1 步，也是「apt 能管移植层」的前提。

### 22.1 先否掉我自己的方案：Replaces 会让改动静默消失

§19.5 原来写的是「10 个重叠路径写 `Replaces: matepad-dby-w09` + `Conflicts`」。
装上确实能过（dpkg 允许 A 覆盖 B 的文件），但 **Replaces 是一次性的**：它只解决
「A 装的时候能不能动 B 的文件」，不解决「B 以后装的时候会不会动 A 的文件」。

底座升级时 dpkg 要写 `/usr/local/sbin/matepad-sensord`，该路径的属主已经是
`dby-w09-extra`，而**底座不会声明 `Replaces: dby-w09-extra`**（它不是我们的包）。
两条路都堵：

- 声明 `Conflicts` ⇒ 我们的包和底座**不能共存**，等于自杀。
- 只声明 `Replaces` ⇒ 底座升级时 dpkg 因文件冲突报错，**用户 `apt upgrade` 卡死**；
  或者在某些顺序下把文件抢回去，我们的补丁消失。

后者的症状特别坏：**不转屏 / 外放没声 / 截屏没反应**，报错里一个字都不提 apt。
这跟我们历史上「release 名变 ⇒ 模块不加载 ⇒ 整屏没触摸」是同一类事故。

(dpkg-divert 也不行：divert 只改「写到哪个路径」，不改「谁拥有这个路径」，
冲突检测仍按原路径做，还是要 Replaces 配合，等于没解决问题。)

### 22.2 正解：文件装到私有目录，靠 file trigger 保证时效

```
data.tar:  /usr/share/dby-w09-extra/overrides/usr/local/sbin/matepad-sensord
postinst:  install -m 755 $OVR/usr/local/sbin/matepad-sensord /usr/local/sbin/matepad-sensord
triggers:  interest-noawait /usr/local/sbin/matepad-sensord
```

- dpkg **不认为我们拥有** `/usr/local/sbin/matepad-sensord` ⇒ 永远不会冲突，
  底座想写就写，`apt upgrade` 一路绿灯。
- 但底座一写那个路径，**file trigger 立刻激活**我们的 postinst，把 overrides 里的
  版本拷回去。所以「底座升级冲掉移植层」这件事在机制上不可能发生。
- 卸载我们包时 dpkg 删掉的是 `/usr/share/...` 那份；原位置留下的是底座最后写的
  内容（或我们的，看谁最后动手）。`postrm` 提示一句
  `apt install --reinstall matepad-dby-w09`，这是唯一能拿到底座原件的办法
  （dpkg 只存 md5，不存内容）。

代价是：这 10 个路径 `dpkg -V dby-w09-extra` 看不到（它不属于我们），要核对只能
比 `overrides/` 里的那份。可接受 —— 相比之下「静默回退」不可接受。

### 22.3 采集侧必须多记一列，否则 deb 造不出来

manifest 的 entry 加 `"base": "<包名>"`（`dpkg-query -S` 问出来的属主），并在目录里
落一份 `base_owned.txt`。没有它，`mk-deb.sh` 没法判断哪些路径能直接装、哪些要绕。

**这里踩了一个把自己套进去的坑**（是同一次真机验收暴露的）：`LOCAL_PKGS` 的正则
是 `^(matepad|dby|linux70|libcamera-matepad)`，而我们的包叫 `dby-w09-extra` —— 正好
命中。后果有两个，都很隐蔽：

| 场景 | 错误行为 | 症状 |
|:--|:--|:--|
| 装完 deb 再采集 | 111 项全部被 `dpkg -S` 认领、且不在 `dpkg -V` 的「被改过」里 ⇒ 全被跳过 | **采集出空表**，打出来的 deb 是空包 |
| 自己的文件被 inject 改过再采集 | `dpkg -V dby-w09-extra` 报「内容不符」⇒ 被当成底座文件 | 下次打 deb 时 101 项全进 overrides，dpkg 不再追踪 |

修法是 `SELF_PKG=dby-w09-extra` 单独排除：`dpkg -V` 不查它（避免误判成底座），
但属主是它的路径**一律采集**且 `base` 留空（它本来就是我们的）。判据变成：

```
属主 == SELF_PKG      → 采，base=""
属主 == 底座包        → 只有 dpkg -V 报「改过」才采，base=<包名>
无属主                → 采，base=""
```

### 22.4 验收（真机，不是模拟）

装之前先用清单把 111 个路径打了个 2.6 MB 的底（`/root/pre-deb/files-pre-deb.tar.gz`）。
内容与采集时一致 ⇒ 安装本身就是幂等的，所以敢直接在现役机器上装。

| 判据 | 结果 |
|:--|:--|
| `dpkg-deb -x` 后逐条比对 manifest | 111/111 sha256 + 权限位一致，0 不符、0 多余路径 |
| `dpkg -i` | 一次通过，无文件冲突；`覆盖底座文件 10 个` |
| `dpkg -V dby-w09-extra` | 空 |
| 装前/装后 111 路径 sha256 | 0 处变化 |
| 31 个单元 enabled 状态 | 与装前逐条一致（`static` 仍 static、`disabled` 仍 disabled） |
| `systemctl disable dby-mtp` 后重装 | 仍 disabled |
| 把 `matepad-sensord` 换成假内容 + `dpkg-trigger` | 触发器把它抢回来（md5 回到 `1446c38f`） |
| 装完 deb 再采集 | 111 项 / base 10 项（不塌陷） |
| 自己包内文件就地改动再采集 | 仍采到，`base` 为空 |

`was-enabled` 那两条是重点：`deb-systemd-helper enable` 是**无条件**的，
直接用它会把用户 disable 过的单元在每次升级时重新打开。正确片段（照 dh_installsystemd）：

```sh
deb-systemd-helper unmask "$u" >/dev/null 2>&1 || true
if deb-systemd-helper --quiet was-enabled "$u"; then
	deb-systemd-helper enable "$u" >/dev/null 2>&1 || true
else
	deb-systemd-helper update-state "$u" >/dev/null 2>&1 || true
fi
```

### 22.5 红线

- **这个包不含 `/lib/modules`**。模块归内核包（L1），所以它永远装不出「内核新、
  模块旧」的错配。反过来内核包的 postinst 必须「先铺模块、后换 itb」。
- `postinst` 里对 `/lib/modules/<release>` 只警告不失败：装机顺序上内核包可能后装，
  硬失败会让 apt 卡在半配置状态。
- **`conffiles` 是 /etc 下全部 34 个**。dpkg 会保护用户改过的那份（升级时留旧版 +
  放 `.dpkg-dist`），这是好事：用户手改过 unit 就说明他有意为之。我们自己的 unit
  没人改过，升级照常覆盖。
- 装了 deb 之后**不要再用 `dby-inject.sh` 改同一个路径**：inject 直接写文件，dpkg
  不知道，`dpkg -V` 会一直报「内容不符」。改内容走新版本 deb（版本号递增），
  或改完立刻重打 deb。
- `Depends: matepad-dby-w09`：缺底座 = 触摸/声音/传感器全哑且不报错，正是要拦的。
  没有底座的 loop 环境用 `--no-depends`，别把这条放宽成 `Recommends`。

---

## 23. 内核包 `linux-image-dby-w09`：模块与镜像同包，切换交给 dby-slot（2026-11-25 05:5x）

`pkg/mk-kernel-deb.sh`，§19.5 第 2 步。产出
`linux-image-dby-w09_7.2.10-dby-w09_arm64.deb`（45 MB / 1471 个 `.ko` + 33 MB 的 FIT）。

包内容只有三样：`/lib/modules/<rel>/`、`/usr/lib/dby-w09/linux-boot/dby-w09.itb`、
`BUILD-INFO`。**装包本身不碰运行中的内核**；换镜像全在 `postinst` 里，交给 `dby-slot`。

### 23.1 为什么内核必须单独成包，而不是塞进 dby-w09-extra

三个理由，按重要性排：

1. **模块必须与内核同时到位。** 历史事故形态是「release 名变 ⇒ `/lib/modules/<release>`
   变了 ⇒ `novatek-n9z` 不加载 ⇒ 整块屏幕没有触摸」，而报错里一个字都不提。模块和
   FIT 在一个包里，dpkg 保证同进同退。反过来 `dby-w09-extra` 刻意**不含**
   `/lib/modules` ⇒ 「内核新、模块旧」这件事在结构上不可能发生。
2. **换内核不该重装移植层。** 一行内核补丁配一次 111 个文件的 L2 安装，纯属浪费。
3. **版本语义不同。** 内核的版本是 release 名（`7.2.10-dby-w09`），移植层的是功能集。
   混在一个包里，`apt` 分不清「该不该重启」。

包名**故意沿用上游的** `linux-image-dby-w09`。版本 `7.2.10-dby-w09` > 他们的 `7.0.14-7`，
所以「从 svesnav 的底座迁到我们的内核」= 一次普通 `apt upgrade`。实测就是这条路径
（设备上原装着上游 `7.0.14-7`）：`dpkg -i` 报「覆盖 (7.0.14-7)」，上游包只有 postinst
没有 postrm，卸载只删掉 1190 个早已缺失的模块文件 + 没人引用的
`/usr/lib/matepad/linux-boot/*`，安全。

### 23.2 引导镜像为什么是「预打好的 FIT」，不是现场拼

设备侧没有 `mkimage`（交叉编静态 aarch64 版缺 openssl 头，§19.5 第 6 步未做）。所以
deb 里直接放打好的 FIT，`postinst` 只做「校验 + 交给 dby-slot」。

代价：**这个 itb 必然带厂商签名固件**（venus 0.6 s 就 probe，那时 rootfs 还没挂，
固件必须在 initramfs 里）⇒ 45 MB 里有 33 MB 是 FIT，`BUILD-INFO` 记
`redistributable: no`，只能自用。剥固件要等静态 mkimage 或 extlinux 三文件启动。

**「内核新、模块旧」不可能，但「镜像新、模块新」也不一定等于能起来** —— 所以真正
的保险是 A/B 槽（§21），不是包本身。

### 23.3 三条实现红线

**① 先模块、后 itb。** 模块随 dpkg 解包落地，`postinst` 只换镜像。第一步就查
`/lib/modules/<rel>/modules.dep` 在不在、有没有 `novatek-n9z`，缺了**硬失败**
（包进 half-configured，用户看得见）。软失败＝「装完了但没生效」，是更坏的结局。

**② `dpkg` 的 PATH 不含 `/usr/local/sbin`。** 这是本轮抓到的真 bug：`dby-slot` 就装在
`/usr/local/sbin`，`postinst` 里写 `command -v dby-slot` 返回空 ⇒ 静默走 fallback
（裸 `cp` 覆盖主路径）⇒ 表面成功、实际丢掉 A/B 保护，正是这个包要防的事。
实测：`env -i PATH=/usr/sbin:/usr/bin:/sbin:/bin sh -c 'command -v dby-slot'` 输出空。
改成绝对路径探测（三个候选路径）。**以后所有 postinst 里调 `/usr/local/*` 都得这么写。**

**③ 已经一样就一个字都不动。** md5 相同直接 `exit 0`。否则 `dby-slot` 会把槽位打成
`testing`，要等 `dby-boot-marker` 90 秒后 `mark-good` —— 而装完不重启没有这个机会，
槽位会永远停在 `testing`。

顺带一个细节：要给 `dby-slot` 传 `FORCE_KERNEL=$REL`。不传的话它只能「猜」版本
（拿 FIT 的 md5 比当前镜像、查快照索引），新镜像一个都对不上就写 `unknown`，
回滚时人看不出那一槽是什么内核。

### 23.4 验收（真机两轮，含一次真切换）

| 判据 | 结果 |
|:--|:--|
| `dpkg -i` 后 `dpkg -V` | 空；1471 个 `.ko`；`modules.dep` 1471 行且含 `novatek-n9z` |
| 正式版（md5 与现役相同） | `启动镜像已是最新版（md5 相同），槽位未改动`；三份 itb + `slots.tsv` 一字未变 |
| 测试版（`+slotA`，包内是 `-c confA` 的 FIT） | 走完整切换：写槽 b → activate b → 主路径换新、**A 槽留旧的** |
| `dby-slot rollback` + `stage` | 主路径回 `6541a6e4`，B 槽同步恢复 |
| 降级重装正式版 | dpkg 警告降级但成功，仍判「已是最新」 |
| `FORCE_KERNEL=9.9.9-probe dby-slot stage` | `slots.tsv` 记 `9.9.9-probe`，不是 `unknown` |

**没验的**：重启后 `uname -r`/`bootconf` 是否如预期。原因是现役镜像和包内镜像 md5 相同
（`6541a6e4`），重启也看不出差别；真正要看这条得等第一次换内核版本，那需要动电源键。

### 23.5 未决

- **release 名一改，旧模块目录会被 dpkg 删掉**。若旧 release 正是运行中的内核，A/B 槽
  回滚回去就变成「有镜像没模块」。`postinst` 里 `keep_old_modules()` 已经在删旧包前把
  `/lib/modules/<old>` 复制成 `<old>.dby-prev`（不属任何包，purge 也不动），但这条**只
  在跨 release 升级时才生效**，至今没有真实场景验过。
- `Image.gz` 默认不放进包（会从 45 MB 涨到 63 MB）。它的唯一用途是「在别处重打 FIT」，
  而 itb 里已经有内核；真要拆可以用 `dumpimage -T flat_dt -p 0`。
- 没有 `dkms`、没有 `linux-headers`。要编外部模块只能在编译机上编好再塞进来。

---

## 24. 首启 setup（L3）：补「manifest 天生采不到」的那四类（2026-11-25 07:xx）

### 24.1 它补的是什么，以及为什么不能进包

manifest 的判据是「系统里有、dpkg 不认领」。有四类东西**同时满足**「不认领」和「每台机器
不同」，所以只能现场生成：

| 目标 | 来源 | 缺了会怎样 |
|:--|:--|:--|
| `/lib/firmware` 里的华为签名分片（adsp/slpi/venus、GPU zap） | `modem` 分区 `image/`、`vendor/firmware` | 没屏 / DSP 卸载失效 / 只能软解 |
| `/usr/share/qcom/sm8250/Huawei/dby-w09` 传感器树 | `vendor/dsp`、`vendor/etc/sensors`、`odm/etc/sensors`、`persist` | 传感器与自动亮度全哑 |
| `/usr/local/share/matepad-sound/smartpa` 功放寄存器表 | `odm/etc/audio` | 外放没声 |
| `/etc/matepad/wlan-mac` + `.link` | 本机 `ath11k` 网卡 | Wi-Fi 报 `00:03:7f:xx` 占位地址 |

装成三个文件：`/usr/local/sbin/dby-device-setup`（驱动）、`dby-firmware`（体检/抽取/复验）、
`dby-provision.sh --hardware-only`（树与 MAC），加一个 `dby-device-setup.service`。

### 24.2 不碰身份，是这一层与「装机 provision」的分界

`dby-provision.sh` 原本是「把系统装到另一张卡」的完整流程：改 hostname、删 machine-id、
删 SSH 主机密钥、建用户。这些在**已经跑起来的机器上做就是事故**，所以加了
`--hardware-only`，只跑第 3、4 节（硬件数据 + 网络标识）。

判据也顺带改了：`provision` 与 `device-setup` 的 root 检查从「不是 root 就拒」改成
**「只有写 `/` 才必须 root」** —— 对着临时 rootfs 或 loop 镜像演练时不必 sudo。

### 24.3 事故记录：空挂载点把 `dsp/` 清空了，9 个文件

第一次真机跑（07:48）之后树从 **647 个文件变成 638**，`dsp/sdsp/` 下 9 个库消失：
`fastrpc_shell_2`、`lib{stabilitydomain,sysmon,sysmondomain,sysmonquery}_skel.so`、
`map_{SLPI_SHARED_LIBS,SSC_SLPI_USER}_8250.slpi.prodQ.txt`、`sns_bring_to_ear.so`、
`wigig_sensing.so`。

链条是这样的：

1. `provision` 判 `have_vendor` 用的是 `[ -d "$SRC_VENDOR/dsp" ]`；
2. super 的 `/vendor/dsp` 是个**空挂载点**（真正的 dsp 是 `/dev/sde7` 那个独立分区），
   `-d` 成立、内容是空的；
3. 于是 `rm -rf "$T/dsp" && cp -a "$SRC_VENDOR/dsp" "$T/dsp"` 把暂存树里的 dsp 换成了
   空目录；
4. 同时 `odm/etc/sensors/config` 被厂商侧覆盖 ⇒ 暂存树与现役树摘要不同 ⇒
   `sync_tree` 走**整棵替换**，把带着空 dsp 的暂存树盖了回去。

**修复三处**（都写进代码注释了）：

- `have_vendor` 追加「非空」判据：`[ -n "$(ls -A "$SRC_VENDOR/dsp")" ]`；
- 新增 `apply_tree`：`-d` 成立但源是空目录时，**一律跳过**（空源永远不该覆盖非空目标）；
- 新增 `merge_tree`：首启一律只补缺、已有的绝不动 —— 目标是运行期学到标定的混合体，
  整棵替换等于按出厂快照回退（现役 647 个文件里 276 个是运行时写的）。

**恢复**：9 个文件全在 `/dev/disk/by-partlabel/dsp` 的 `sdsp/` 里，`cp -a` 拷回，
逐文件 sha256 与事故前清单（`/tmp/t1.sum`）完全一致 —— 647 恢复。

唯一没恢复的是 `odm/sensors/config/tcs3408_i2c_0.json`：它被 `odm` 分区的现行版本覆盖
（sha `eb08eb12` → `9bb0ff19`）。这一份**本来就是 odm 侧配置**，现行版本是正源，接受；
差异只在其中一处 `data` 字段。

### 24.4 判据更正：`probe` 全绿 ≠ 目标齐了

`dby-firmware probe` 回答的是「**源**能不能给 + 发行版那几个在不在」——它对 zap/adsp
看的是 vendor 分区，源能抽就记「可抽」。首次把 dev-setup 写成「probe 绿就跳过 extract」
时，模拟环境里 probe 报「在/可抽 11，缺 0」，而目标 `/lib/firmware` 一个 zap 都没有。

改成 `verify`（只看目标）做判据，`extract` 之后**再 verify 一次**定 rc。
模拟环境实测：`目标不齐：在 5 / 缺 10` → `写入 74` → `verify 复验全绿`。

### 24.5 幂等与标记

不靠 stamp 跳过。下层各自幂等：`verify` 看目标、`merge_tree` 只补缺、MAC 沿用已有文件。
标记 `/var/lib/dby/device-setup.ok` 只用来避免每次开机白扫 647 个文件的摘要，而且
**只在全部判据都绿时才写** —— 有缺口就不写，下次开机再试（试到齐为止）。
`/var/lib/dby/device-setup.state` 是记账，不参与判定。

### 24.6 验收（真机，2026-11-25 07:5x）

| 项目 | 结果 |
|:--|:--|
| 现役机器首次跑 | 树 647 → **638（事故）**，9 个文件从 dsp 分区恢复后回到 647，逐文件 sha256 与事故前一致 |
| 修复后重跑 | `传感器树：647 个文件一个不缺`；功放表 3 组各 `7 个文件一个不缺`；`TREE-UNCHANGED`（`/tmp/t4.sum` 与 `/tmp/t5.sum` 全等） |
| `systemctl start`（有标记） | `ConditionResult=no`，`was skipped because of an unmet condition check` |
| 删标记后 `systemctl start` | `ConditionResult=yes`、`Result=success`、重新写 ok + state；`/run/dby-setup` 无残留挂载 |
| 模拟根「从零造」 | 固件 `在 5/缺 10` → `写入 74` → 复验全绿；树 325 个文件；MAC 写入；标记 ok |
| 模拟根复跑 | `325 个文件一个不缺`、`目标已齐（verify 全绿），不用动` |
| deb 安装 | 115 项（+4：`dby-device-setup`、`dby-firmware`、`dby-provision.sh`、unit）/ 105 新路径 + 10 override；`dpkg -V` 空；`systemctl is-enabled` = enabled |

### 24.7 未决

- **纯净镜像首启这条路还没真跑过**。它要求首启时能 `losetup` + 挂 erofs 拿到
  super 的 vendor/odm，而 `dby-hm-mount.sh` 依赖 `/usr/bin/python3`；底座一定有，
  但「首启那一刻它是否已可用」没验。现役机器的 `/mnt/hm` 是我手动挂的，走的是
  「复用已挂载」分支，绕过了这条。
- 固件是内核 probe 时申请的：**这次补进去对本次运行无效**，重启才生效。所以纯净
  镜像的首启仍然必须有屏才能跑完 —— 这就是 §19.6 那条「自用包阶段 itb 仍带固件」
  仍然成立的原因。
- `--bt-device`（用设备侧蓝牙 tlv 而非发行版）没接进 device-setup。

---

## 25. 本地 apt 仓（L2 的更新通道）：flat + 自算索引，`dby-repo.sh`（2026-11-25 08:xx）

### 25.1 形状照抄底座，而不是照抄 Debian

底座那条源长这样（`/etc/apt/sources.list.d/` 里的 deb822）：

```
Types: deb
URIs: https://github.com/svesnav/kubuntu-dby-w09/releases/download/apt/
Suites: ./
Signed-By: /usr/share/keyrings/matepad-archive-keyring.asc
```

`Suites: ./` = flat 仓：源根目录下直接放 `Packages` / `Release`，没有 `dists/`。我们的仓
做成同一个形状，只是 `URIs:` 换成 `file:/opt/dby/repo`：

```
/opt/dby/repo/
  pool/dby-w09-extra_7.2.10-dby-w09-2_arm64.deb
  pool/linux-image-dby-w09_7.2.10-dby-w09_arm64.deb
  Packages  Packages.gz  Release  Release.gpg  InRelease
```

**为什么不用 `dists/`**：那套结构解决的是「一个源同时服务多架构、多 suite、多组件」，
代价是 `pool/` + `dists/<suite>/<component>/binary-<arch>/` 两层索引、`by-hash/`、
以及 `Release` 的层级关系。我们只有 arm64、一个 suite、两三个包 —— 多出来的全是
手工会出错的地方（写错一层目录，症状是 `apt update` 报 404 而不是报配置错）。

形状一致还有个运维上的好处：排障只懂一种形状。用户看 `apt-cache policy` 里
`file:/opt/dby/repo ./` 和 `https://github.com/... ./` 并排，一眼就知道两条源同构。

### 25.2 索引自己算

**实测先纠正一个直觉**：`dpkg-scanpackages` 本机和平板都有（`/usr/bin/dpkg-scanpackages`），
缺的是 `apt-ftparchive`（出 `Release` 的标准工具，两边都没有）。所以真正的约束是
「`Release` 反正得自己写」，而不是「`Packages` 没工具生成」。

既然 `Release` 自己写，`Packages` 也自己出 —— 一条链只有一个实现：

- 不会出现「`dpkg-scanpackages` 换版本，字段顺序或 `Filename` 写法变了（传 `.` 给
  `./pool/x.deb`、传 `pool` 给 `pool/x.deb`），`Release` 里的校验和跟着漂」这种跨工具耦合；
- `sha256`/`size` 本来就要算一遍给 `verify` 用，两处共用一个实现，`verify` 才有意义；
- 只依赖 `dpkg-deb`（dpkg 本体，一定有）+ `find`/`awk`/`gzip`。

`Description` 的续行是「空格开头」的多行字段，`dpkg-deb -f` 原样吐出，只用 awk 在
末尾补 `Filename`/`Size`/`MD5sum`/`SHA256`（并先剔掉可能撞车的同名字段）—— 拆行重排是
这里最容易写错的地方。

### 25.3 默认签名，密钥与仓分开存

密钥在 `/etc/dby/repo-gpg`（mode 700），公钥导出到 `/usr/share/keyrings/dby-local-repo.asc`，
源行写 `Signed-By:`。**私钥不能跟仓放一个目录**：仓是要被拷来拷去的（U 盘、另一张卡、
备份里），私钥跟着走等于没签。

这一层挡的不是「本机 root 干坏事」（root 想干嘛都行），而是：

- 仓放在**另一张卡/U 盘**上时，卡上的 deb 被换掉 —— 换了 deb 就过不了 `Release` 里的
  校验和，而 `Release` 是被签过名的；
- 从别处拷来一个「看起来一样」的仓，`apt update` 会直接报签名不符，而不是静默装上。

`--no-sign` 退成 `Trusted: yes`，只用于演练。此时 `source` 会打一行警告把后果说清楚
（这个仓里的任何 deb 都等于 root 权限）。

### 25.4 三个「静默无效」，都是实测踩出来的

| 症状 | 真因 | 修法 |
|:--|:--|:--|
| `add` 完 `apt-get upgrade` 说「无事可做」 | 只重建了索引，apt 手里还是旧列表 | `scan` 末尾自动 `apt-get update`（只刷这一条源，不带 `SourceParts`，离线时不会顺带报一串网络错） |
| 同版本号换内容，装的时候报 hash sum mismatch | apt 认为「已是最新」不动，索引里的校验和又对不上 | `add` 时比对 sha256，同版本不同内容**直接拒**，提示加 revision |
| 先签后改 `--no-sign`，`apt update` 报 NO_PUBKEY | `source` 原来看「本机有没有公钥文件」，公钥还在就写 `Signed-By`，而 `Release` 已经不签名了 | 判据改成「仓里有没有 `InRelease`」；签名仓但本机没公钥时直接报错，不静默降级 |

第一条最值得记：脚本自己知道索引变了，用户不知道 —— 这类「什么都没发生」最费时间。

### 25.5 版本号：revision 后缀，回退要 `--allow-downgrades`

内核 release 不变而包内容变了（加文件、改脚本）就加 revision：`7.2.10-dby-w09` →
`7.2.10-dby-w09-2`（`mk-deb.sh --version`）。Debian 语义里这是 upstream 版本
`7.2.10-dby-w09` + revision `2`，dpkg 排序正确；将来内核升到 7.2.11 时 upstream 变大，
revision 从 1 重新算也不会排错。

回退：`apt-get install --allow-downgrades dby-w09-extra=7.2.10-dby-w09-1`。
apt 1.1 起降级必须显式加这个开关，否则报错并停手 —— 这是好事，但不知道的话会以为
「回退坏了」。`prune` 默认留 2 版就是为了这条路。

### 25.6 验收

**本机演练（`--root`，不需要 sudo）**

| 项目 | 结果 |
|:--|:--|
| `add` 两个真 deb → 自动 `scan` | `索引 2 个包`，`已签名`，`Packages` 里 `Filename/Size/MD5sum/SHA256` 齐 |
| `verify` | `2 项一致，0 项有问题` |
| 篡改 pool 里一个字节 | `sha256 不符`，`1 项有问题`，退出码 1 |
| 手工塞一个 deb 不 scan | `磁盘上有、索引里没有（跑一下 scan）` |
| `prune --keep 2`（4 个版本：7.2.9 / 7.2.10 / 7.2.10-1 / 7.2.11） | 留 `7.2.11` 与 `7.2.10-1`，删另外两个；再跑一次 `删了 0 个旧版本` |
| 真 apt 解析（`Dir::Etc::sourcelist=` 指单文件） | `获取 InRelease [1,260 B]` + `Packages`，无 `Conflicting distribution`、无 `NO_PUBKEY` |
| `--root` 下 `source` | 只写文件、不跑 `apt-get update`（演练不该碰本机 apt 状态） |

**真机（2026-11-25 08:0x–08:2x）**

| 项目 | 结果 |
|:--|:--|
| `dby-repo add` 两个 deb | `/opt/dby/repo` 建成，`InRelease/Release/Release.gpg/Packages{,.gz}` 齐，公钥落 `/usr/share/keyrings/dby-local-repo.asc` |
| `dby-repo source` | 写 `dby-local.sources`（`file:/opt/dby/repo` + `Suites: ./` + `Signed-By:`），随后 `apt-get update` 静默成功 |
| `apt-cache policy` | 两条包都显示 `500 file:/opt/dby/repo ./ Packages` |
| `apt-get update`（全源，含网络） | 阿里云 + svesnav 正常；只有 brave 源连不上（与本仓无关，早就有） |
| 重装同版本（`--reinstall`） | 解包 → postinst `覆盖底座文件 10 个` → `dpkg -V` 空 |
| 出 `-1` 新版本 → `add` → `apt-get -s upgrade` | `Inst dby-w09-extra [7.2.10-dby-w09] (7.2.10-dby-w09-1 ...)`，真升后 `dpkg -V` 空 |
| 出 `-2`（含 `dby-repo` 自身）→ 升 | `dby-w09-extra 7.2.10-dby-w09-2`，`dpkg -S /usr/local/sbin/dby-repo` 指向本包，`dpkg -V` 空 |
| 回退 `--allow-downgrades` 到 `-1`，再升回 `-2` | 两次都 `dpkg -V` 空，`覆盖底座文件 10 个` 每次都跑（file trigger 生效） |
| `prune --keep 2` | 丢掉最老的 `7.2.10-dby-w09`，留 `-1`/`-2`；`verify` `3 项一致` |
| `dby-selfcheck` | **73 通过 / 0 失败 / 3 警告**（笔 HOG 未 StartNotify、自动亮度开关关、备份在根分区 —— 都是环境项，与本次无关） |

### 25.7 未决

- **仓在根分区**：跟 `dby-backup` 一样，卡坏了它一起没。要防卡坏得把仓放到 U 盘
  （`dby-repo --repo /media/<U盘>/dby-repo`，源行自己指过去）。没有自动做这件事 ——
  写卡动作不该由脚本替用户决定。
- **`dby-repo` 自己的首装**：它现在在 `dby-w09-extra` 包里，但「装第一个包」这一步
  仍然要 `scp` + `dpkg -i`。想彻底闭环得让 L0 底座带它，或者让 App 侧写卡时预置。
- **多机共享一个仓**：现在是每台机器一份。同一个仓给多台机器用没有任何机制问题
  （flat 仓与主机无关），但没验过 NFS/HTTP 两种挂法；`file://` 走的是最保守的一条。
- **`Release` 没有 `Valid-Until`**：本地仓没有「过期」概念，也就不会因为时钟漂移
  拒绝更新。要是以后挂到 HTTP 上给多机用，这条要补。

## 26. L0 落地：底座从「GitHub 直连」改成「本地验签镜像」（2026-11-25 18:xx）

§19.5 第 5 步的最后一环。此前 `mk-cardimg.sh` 只能装我们自己打的 deb，底座
（`matepad-dby-w09` 及其 25 个同仓包）进不了镜像，于是有了 §19.4 那条自相矛盾的
现状：**卡能开机、能进桌面，但触摸/声音/传感器全哑，且一条错误都不报**。

### 26.1 为什么不能直接在 chroot 里加那条源

底座仓是 GitHub release 资产（`…/releases/download/apt/`），apt 会先 302 到
`objects.githubusercontent.com`：

| 路径 | 实测 |
|:--|:--|
| 本机直连 `github.com` | 超时 |
| 平板直连同一条源 | 32 kB/s（9 KB 索引能拿到，19 MB 内核包要 10 分钟） |
| 第三方镜像代理（`ghfast.top` 等） | 200 / 8~11 kB/s → 实际 25 个 deb 6.2 MB 十几秒 |

走代理是唯一现实中可行的路，但**代理是能改内容的第三方**。所以关键不是「能不能下」，
而是「下回来敢不敢装」。

### 26.2 分工：代理搬，本地验

svesnav 的仓是正常签名仓（`InRelease` + `Release.gpg`，ed25519，公钥随包分发）。
于是三档校验就足够把代理降级成「只会拒服务」：

1. `gpgv --keyring keys/matepad-archive-keyring.gpg` 验 `InRelease` 与
   `Release.gpg`（公钥在 `pkg/keys/`，与包里那份 md5 一致）；
2. `Release` 的 `SHA256:` 段对 `Packages` / `Packages.gz`；
3. 每个 deb 对 `Packages` 里的 `SHA256`（并按 `Size` 反查）。

代理要伪造，得先伪造 ed25519 签名 —— 那是另一类问题了。

**`gpgv` 只吃二进制钥匙环**，仓里放的是 ASCII armor（apt 的 `Signed-By` 直接吃 armor，
人眼也好读），所以脚本落盘时 `gpg --dearmor` 一份到缓存目录，不进 `keys/`。

### 26.3 镜像形态：就是一个 flat 仓

`mk-mirror-svesnav.sh` 把 `Packages`、`Packages.gz`、`Release`、`Release.gpg`、
`InRelease` 与 deb 平铺在一个目录里 —— 与底座那条源同形状（`Suites: ./`）。
构建时整目录拷进 chroot 的 `/opt/dby/mirror-svesnav`，加一条：

```
Types: deb
URIs: file:/opt/dby/mirror-svesnav
Suites: ./
Signed-By: /usr/share/keyrings/matepad-archive-keyring.asc
```

apt 验的就是 svesnav 那份 `InRelease`（原样搬过来的），所以 `file:` 源和 https 源
在信任链上没有区别 —— 不需要 `[trusted=yes]`，也不需要自己重签 `Release`。

跳过两个包：`bluez-source`（97 MB，只有开发者要）、`linux-image-dby-w09` 7.0.14-7
（我们 7.2.10 同名更高版本，走 `--deb`）。其余 25 个全抓 = **6.2 MB**。

### 26.4 构建期的三个坑（都会静默）

| 坑 | 症状 | 做法 |
|:--|:--|:--|
| `policy-rc.d` 不写 | chroot 里 postinst 的 `systemctl` 卡住/失败 | 写 `exit 101`，**装完立刻删**；忘了删 = 实机上所有服务都不启动，而且没人会想到查它（`cleanup()` 里也删一遍兜底） |
| `resolv.conf` 不存在 | 底片里这个文件本来就没有（systemd-resolved 运行期才建）→ `apt update` 解析不了域名 | 临时写宿主的真内容，装完删掉恢复原样 |
| 装完不回读 | apt 退出码 0 也可能是「装了一半」 | `dpkg-query -W -f='${Status}'` 必须是 `install ok installed`；紧接着 `dpkg -V` 必须空 —— 这条同时能抓到「我们预铺的 keyring 与包里那份不一致」 |

另外：`/proc` `/sys` `/dev` 必须 `--rbind` 进 chroot（`/dev/pts` 跟着走），
卸载要倒序 + `umount -R`，否则会留下挂着的 chroot，下次 `rm -rf` 就删到宿主。

### 26.5 验收（`rel3.img`，2026-11-25 18:2x）

| 项 | 结果 |
|:--|:--|
| 构建耗时 | 3 分 30 秒（含 apt update 42.8 MB / 27 s，装包走 qemu） |
| 产物 | 6.0 GB 逻辑 / 3.3 GB 实占（6144 MB 分区） |
| 底座 | `matepad-dby-w09 1.39 install ok installed`，152 个路径 |
| 我们的包 | `dby-w09-extra 7.2.10-dby-w09-3`、`linux-image-dby-w09 7.2.10-dby-w09` |
| `dpkg --audit` | 空 |
| 模块 | 1471 个 `.ko`，`modules.dep` 1471 行含 `novatek-n9z` |
| 单元 | 11 个 `dby-*` + 13 个 `matepad-*` enabled；`serial-getty@ttyGS0` 也在（USB 串口救援） |
| 覆盖层 | 移植层盖掉底座 10 个文件（file trigger 生效） |
| 残留 | 无 `policy-rc.d`、无临时源、无镜像目录、无 `/etc/resolv.conf` |
| 身份 | 无 uid≥1000 账号、`/etc/hostname=matepad`、`machine-id` 为空、无 ssh host key |
| 首启戳记 | `growroot.done` / `device-setup.ok` / `/swapfile` 全不存在 |

**未验**：写进卡、首启、触摸/声音是否真的活。静态判据只能证明「包都在、文件都对」，
证明不了「驱动真的绑上了设备」—— 这台的既有教训是两者经常不一致。

### 26.6 一个不显然的结论：底座的两个「重建包」其实没被用上

底座仓里有 `bluez*` / `libbluetooth*` / `qtwayland5*` / `libqt5wayland*` 的 `+matepad1`
重建版，`preferences.d/matepad` 给它们 `Pin-Priority: 1001`。但**现役能用的那台机器上装的
是 Ubuntu 原版**（`bluez 5.72-0ubuntu5.8`、`qtwayland5 5.15.13-1`），说明这套重建不是
「设备能跑」的必要条件，至少不是对笔/BLE 的必要条件。

所以镜像里也不强行升级它们（`apt install 底座` 不会动已满足的无版本依赖）。
好处是镜像与「已验证能用的那台」版本完全一致；代价是**用户以后跑 `apt upgrade` 时，
pin 会把它们拉到 `+matepad1`**，那条路我们没验过。要彻底避免就删掉
`preferences.d/matepad`，但那会偏离上游的意图 —— 暂时保留，记在这里。
