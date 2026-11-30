# 内核部署固化：五个不稳定源与修复（2026-11-23）

用户原话：「总感觉你这样弄不稳定，也不像是长期能稳定跑的方案」。

结论：**这个感觉是对的**。此前的部署方式是层层补丁，每一层都依赖上一次留下的手工状态。
本文档记录五个具体根因（都有证据）、修复方式、以及固化后的重建流程。

---

## 1. 五个不稳定源

### 1.1 release 名每编一次就变，模块目录跟着漂

**证据**

```
$ cat build/include/config/kernel.release
7.2.10-g6fdab1d43d29
$ grep LOCALVERSION build/.config
CONFIG_LOCALVERSION="-g6fdab1d43d29"
# CONFIG_LOCALVERSION_AUTO is not set
```

**根因不是 `LOCALVERSION_AUTO`**（它是关的），而是 `CONFIG_LOCALVERSION` 被手工写成了 git hash。
更隐蔽的是第二层：`scripts/setlocalversion` 在 `LOCALVERSION_AUTO` 关闭时走 `scm_version --short` 分支，
**只要 HEAD 不在带注释的 tag 上，就无条件输出 `+`**；树脏则再输出 `-dirty`。

**后果**：`/lib/modules/<release>` 目录名每次都变。这就是「换内核必须整套装模块」这条铁律的真正来源——
不是模块需要重装，是目录名换了，`depmod` 找不到依赖，`novatek-n9z` 不加载 ⇒ 整块屏幕没触摸。

实测积压：`7.0.14-dby-w09` / `7.2.10` / `7.2.10-g6fdab1d43d29` / `7.2.10.old-1900`，共 803 MB。

**修复**

| 项 | 值 |
|---|---|
| `CONFIG_LOCALVERSION` | `"-dby-w09"` |
| `CONFIG_LOCALVERSION_AUTO` | 关闭（`is not set`） |
| 源码树 | 必须干净（否则 `-dirty`） |
| `v7.2.10` 注释 tag | 必须指向 HEAD（否则 `+`） |

验证：

```
$ make -s kernelrelease
7.2.10-dby-w09
```

### 1.2 固件加载早于根文件系统，靠 rebind 脚本抢救

**证据（一次开机的 dmesg 时间线）**

| 时刻 | 事件 | 结果 |
|---|---|---|
| 0.6 s | `qcom-venus` probe `venus.mdt` | `-2` |
| 0.767 s | `slpi.mdt` | `-2` |
| 1.15 s | `htbtfw20.tlv` | `-2` |
| 1.44 s | `ath11k/QCA6390/amss.bin` | `-2` |
| **1.735 s** | `/dev/mmcblk0p1` 才挂载 | — |

`CONFIG_FW_LOADER_USER_HELPER_FALLBACK is not set` ⇒ 失败后**不会**走 udev 重试，驱动永久放弃。

于是有了 `dby-pci-rebind`（WiFi）、`dby-bt-rebind`（蓝牙）、venus 手工 bind 三个补救脚本。
其中 `dby-pci-rebind ath11k_pci` 曾在 2026-11-22 触发整机 warm reboot（QCA 冷启动副作用）。

**修复**：把固件全部打进 FIT 的 initramfs（= 内核在 initcall 阶段就能读到的 `/lib/firmware`）。

打包内容（29 MB，压缩后 13.7 MB）：

| 路径 | 大小 | 用途 |
|---|---|---|
| `qcom/sm8250/huawei/dby-w09/`（adsp/slpi/a650_zap/venus 全套 61 文件） | 24 MB | 音频 DSP、传感器 DSP、ZAP、视频编解码 |
| `qcom/dby-w09/venus.*` | 含在上 | dts 实际引用的 venus 路径 |
| `ath11k/QCA6390/hw2.0/{amss,m3,board-2}.bin` | 4.1 MB | WiFi |
| `qca/htbtfw20.tlv.zst` + `qca/htnv20.bin.zst` | 0.2 MB | 蓝牙 |

itb：20.6 MB → 33.7 MB。

### 1.3 ramdisk 构建底子是 `/tmp` 里的临时文件，且已与备份不一致

**证据**

```
/tmp/fitold/fit-ramdisk.bin          9 个条目，无任何固件（干净版）
dist/fit-ramdisk-with-venus-fw.gz   26 个条目，只有 venus
设备上 /dby-w09-kubuntu.itb 里的 ramdisk   1.2 MB = 干净版
```

`mk-ramdisk-fw.sh` 以 `/tmp/fitold/fit-ramdisk.bin` 为底子。那份现在是干净版，
所以再跑一遍脚本，venus 固件会**无声消失**。而且 `/tmp` 一清就没了。

**修复**：`dist/dby-mk-ramdisk.sh` 改为**从 itb 自己 dumpimage 抽底子**（`-p 2`），
不再依赖任何手工临时文件；装配后校验 9 个关键固件是否齐全，缺一个就拒绝打包；输出 manifest（路径 + 大小 + sha256）。

### 1.4 构建产物与设备上跑的东西不是一回事

**证据**

```
build/arch/arm64/boot/Image      20:32 编的
build/arch/arm64/boot/Image.gz   17:53 编的   ← 早 2.5 小时
/dby-w09-kubuntu.itb             18:55 打的   ← 用的是 17:53 的 Image.gz
```

即「编了新内核但没重新打包 FIT」，设备跑的其实是几小时前那个。

**修复**：`dist/dby-rebuild.sh` 把整链固定成一条命令，每步都强制校验 release 名，
最后输出四个 sha256（kernel / dtb / ramdisk / itb）到 `build-out/BUILD-<release>.txt`。

### 1.5 启动服务靠 ExecStart 覆盖拼，且一个已封存的实验还在每次开机跑

**证据**

- `dby-late-bringup.service` 原体的 ExecStart 有 4 条，drop-in `10-critical-order.conf` 全部覆盖成 6 条。
  漏一个 `-` 前缀 ⇒ 整个 oneshot 中止 ⇒ 后续 WiFi/蓝牙/Venus 全不执行（2026-11-23 实际发生过）。
- `dby-once.service` = **ICE key 实验**（B 线，2026-11-23 已封存），仍然 `enabled`，每次开机跑。
- `dby-adsp.service` 与 `dby-late-bringup` 都在拉 adsp（幂等，无害重复）。

**修复**

- `dby-once` → `disabled`（ICE 线已归档到 `archive-ice-2026-11-23/`）
- 新增 `dby-selfcheck.service` + `/usr/local/sbin/dby-selfcheck-boot`：开机 40 秒后跑一遍
  `dby-selfcheck`，把 FAIL/WARN 逐条写进 journal（`-t dby-selfcheck`），结果留 `/run/dby-selfcheck.txt`
- 拆成独立 unit **暂不做**：固件进 initramfs 后这些 rebind 会自愈（脚本幂等，检测到已 live 直接退出），
  先留作保险跑一次，验证自加载成功后下一轮再精简

### 1.6 附带清理

| 项 | 前 | 后 |
|---|---|---|
| 死模块目录 | 4 个 803 MB | 2 个 429 MB（新 + 当前在跑的回滚点） |
| 快照库 `/var/lib/dby/snapshots` | 60 个 1.3 GB | 6 个 131 MB |
| `/` 下手工业 itb 备份 | 73 个 1.4 GB | 2 个 40 MB（两个关键回滚点） |

净腾出约 2.6 GB（123 G → 120 G used）。

---

## 2. 固化后的重建流程

```bash
# 改代码 → 提交（必须，否则 release 名带 -dirty）
cd ~/src/k72/linux-7.2.10 && git add -A && git commit -m "..."

# 一条命令重建内核 + initramfs + FIT
bash ~/src/k72/dist/dby-rebuild.sh
```

脚本内置前置检查：树干净 / `v7.2.10` tag 在 HEAD / `CONFIG_LOCALVERSION` 正确 /
release 名等于 `7.2.10-dby-w09` / 关键模块 `novatek-n9z` + `icc-osm-l3` 存在。
任一不满足直接退出，不会产出半成品。

只换了内核代码、固件没动时用 `--keep-ramdisk` 省时间。

产出：

```
build-out/dby-w09-7.2.10-dby-w09.itb     33.7 MB
build-out/BUILD-7.2.10-dby-w09.txt       四个 sha256
dist/fit-ramdisk-dby-w09.gz              13.7 MB
dist/fit-ramdisk-dby-w09.manifest        99 条目清单
```

部署仍是手工两步（脚本会打印现成命令），因为切 FIT 必须有人看着重启。

---

## 3. 重启后的验证清单

第一件事不是看桌面，是确认固件是否真的自加载了（这决定能不能精简掉 rebind）：

```bash
# 关键：应该没有任何 -2，且不需要 rebind
journalctl -k -b | grep -iE "direct firmware load.*fail|slpi|htbtfw|amss|venus" | head

# rosysfs 判据
cat /sys/class/remoteproc/remoteproc*/name /sys/class/remoteproc/remoteproc*/state
ls /sys/class/ieee80211/
hciconfig hci0 | head -3
ls /dev/video1* /dev/fastrpc-sdsp

# 整体
dby-selfcheck
```

成功的标志：

1. `dmesg` 里 **没有** `Direct firmware load for ... failed with error -2`
2. `dby-late-bringup` 的 rebind 全部打印 `already live/ running` 并早退
3. `dby-selfcheck` 60+ 项通过，笔的 hidraw 出现
4. `dby-selfcheck` 的日志里能看到 `开机自检通过`

第 1、2 条成立 ⇒ 下一轮可以把 `dby-late-bringup` 里的 rebind 整段删掉，只留 `dby-audio-route`
（DPCM 路由与固件无关，必须留）。

---

## 4. 遗留与风险

- **本轮未验证**：新 initramfs 首次真机启动（14 MB ramdisk 解开占 29 MB RAM，正常）。
- **`dby-rollback --auto` 不自动**：没有 boot counter 自动触发回退，起不来只能从鸿蒙侧换 itb：
  ```
  mount -t ext4 -o rw /dev/block/mmcblk1p1 /mnt
  cp /mnt/dby-w09-kubuntu.itb.bak-g6fdab1d-1123 /mnt/dby-w09-kubuntu.itb
  ```
- **ext4 健康**：`clean with errors`、Mount count 334、Last checked 2026-11-02，
  需关机后 `e2fsck -f`（本轮未做）。
- **`/lib/modules` 里 `7.2.10-g6fdab1d43d29`（346 MB）留作回滚点**，确认新内核稳定后可删。
- **`systemd-modules-load` 的 `nt36523_thp` / `nb7vpq904m` 虚警**仍在（前者是遗留模块名，
  后者是 modprobe 读了旧 release 的缓存），不影响功能。
