# w09 Linux —— 鸿蒙侧装机 App（2026-11-25）

## 0. 先说一次搞错的地方

用户说「软件名字的话叫 w09 linux 吧」，我把它落到了**发行版**上：改 `/usr/lib/os-release`
的 `NAME`/`PRETTY_NAME`/`LOGO`、`/etc/lsb-release`、往 hicolor 里装了系统图标，
还打进了 `dby-w09-extra` 的 -3 版。

他要的是**装在鸿蒙里的那个 App** —— 也就是上游 `svesnav/dby-w09-installer` 对应的那件事。
判据其实早就在 `PARITY.md` 里写着「鸿蒙侧装机 App：svesnav ✅ / 我们 ❌」，我没去看这一行。

两个概念在这一步之前一直混着：

| | 是什么 | 名字归谁 |
|:--|:--|:--|
| 发行版名 | `os-release` 的 `NAME`/`PRETTY_NAME`，`hostnamectl` 显示的那行 | 属于 L0 底座；**hostname 由用户首启时定**（`dby-provision --hostname`，默认 `matepad`） |
| App 名 | 鸿蒙桌面上的图标文字、`applicationLabel` | 这次定的 **w09 Linux** |

`dby-device-setup.sh` 第 18 行原本就写着「**不碰身份**：不建用户、不改 hostname」——
这条边界是对的，错的是我把 `NAME` 当成了品牌位。

## 1. App 的边界（不是暂定，是 DESIGN §19.4 定的）

| 做 | 不做 |
|:--|:--|
| 写镜像到 SD 卡、`resize2fs` 铺满 | **不写内核**。内核是 `linux-image-dby-w09` deb |
| 从本机拷设备数据（固件、传感器树、MAC） | 不装桌面、不配用户环境（首启 `dby-device-setup`） |
| 写 BCB（`misc` 分区）设启动项 | 不管日常更新（本地仓 `dby-repo`） |

理由是发版节奏：App 在鸿蒙里跑，一次改版要重写卡；`apt` 一天能迭代十次。
历史上每次内核更新都跟着「重刷 16 GB 镜像」，那条路已经废掉。

## 2. 0.1.0 的范围：只做体检

界面三张卡，全部只读；三项都不是「绿」时按钮不亮：

- **机型**：`/proc/device-tree/model`，取不到退回 `Build.MODEL` + `Build.DEVICE`。
  判据是含 `DBY` 或 `W09`。写卡脚本里的分区表、固件路径全按这块板写死，换机必错。
- **系统**：`API` / `Android 版本` / `Build.HARDWARE`。用来区分「现在在鸿蒙侧」还是
  「已经启动到 Linux」——同一个 App 两边都能跑，看到 `qcom` 就知道还在鸿蒙。
- **Root**：真跑一次 `su -c id`。

按钮点下去只说「还没接上」。写卡是 dd 到块设备，没有撤销，先把「不该写的场景挡住」做实。

## 3. 三个坑，都是实测撞出来的

### 3.1 `File.exists()` 在 App 里对 `/system/bin/su` 返回 false

这台机器 `/system/bin/su` 确实存在（`root:shell 755`，307792 字节），但 App 跑在
`untrusted_app` 域，SELinux 不让读这个路径，`exists()` 直接 false。

**按文件判会把「有 su」判成「没 su」**，而且是最坏的那种错：把人挡在门外还给了个假原因。
第一版就是这个错，界面写着「没有 su，需要先解锁」。改成真执行 `su -c id`，看输出里有没有
`uid=0`。

### 3.2 `su` 在没授权时会挂住

`su -c id` 没拿到授权时会弹框并**一直等**，`Process.waitFor()` 也就一直等，
整个探测线程卡在授权框上（界面永远停在空白卡片）。

所以 `exec()` 必须带超时，而且要把三种结果分开：

| 返回 | 含义 | 界面 |
|:--|:--|:--|
| `null`（`ProcessBuilder.start()` 抛异常） | 真没有 su，进程都起不来 | 红：没有 su |
| `""`（超时被 `destroyForcibly`） | 有 su，在等授权 | 黄：有 su，当前未授权 |
| 含 `uid=0` | 已授权 | 绿 |

「起不来」和「起来了但没等到」是完全不同的两件事，用同一个返回值就分不出来。

### 3.3 通栏排版在 2560 宽的板子上读不进去

第一版直接通栏，一行能排 120 个字，左右两端要转头看。改成内容最大宽度 660dp、
`FrameLayout` 里居中，`ScrollView` 仍负责滚动。

`LinearLayout` 没有 `maxWidth`，所以宽度在代码里算：
`minOf(screenWidth - 48dp, 660dp)`，在 `post {}` 里设——要等布局完才知道真实屏宽。

## 4. 图标：同一套几何，按 Android 规范重排

桌面那个终端图标（`dist/branding/mk-w09.py` 定稿）是 256 网格、铺满画布。App 图标不能直接
搬：自适应图标是 108 网格、**内容必须落在中心 72 的安全区里**，四周 18 会被各种遮罩裁掉。

| 层 | 内容 | 依据 |
|:--|:--|:--|
| background | 竖向渐变 `#263A46 → #15222A`，铺满 108 | 任何遮罩都只裁边不裁内容 |
| foreground | 三点 + `> w ▮`，x 33..75、y 33.6..74 | 全部在安全区内 |
| monochrome | 同形状，全白 | Android 13 主题图标会按壁纸重新染色，**只能有一层不透明色**，留 alpha 可以、留颜色变化会被抹平 |

第一版把内容放在 30..72（中心 51），在鸿蒙的 squircle 遮罩下明显偏右下、光标几乎贴边。
收到 33..75（中心 54）之后才正。

`tools/mk-icon.py` 出 API 26 以下的 PNG 回退（48/72/96/144/192），形状自带（方形 22% 圆角
/ 圆形），因为 PNG 没有遮罩可以依赖。改坐标要改**两处**（矢量 XML 与 `mk-icon.py`），这是
唯一重复的地方——aapt 与 cairosvg 不共用一个解析器。

鸿蒙桌面会在图标下垫一层浅灰底板（微信、QQ 也一样），那是它的统一处理，我们控制不了。

## 5. 构建链

本机原本没有 JDK / Gradle / Android SDK，这次装齐：

| 组件 | 版本 | 位置 |
|:--|:--|:--|
| JDK | OpenJDK 17.0.21 | apt `openjdk-17-jdk-headless` |
| Gradle | 8.7 | `/opt/gradle-8.7`，`/usr/local/bin/gradle` 软链 |
| cmdline-tools | 11076708 | `~/android-sdk/cmdline-tools/latest` |
| SDK | platform 34 / build-tools 34.0.0 / platform-tools | `~/android-sdk` |

```sh
export ANDROID_HOME=$HOME/android-sdk JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
gradle :app:assembleDebug      # 5.0 MB
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

**踩过的构建坑**：`gradle ... 2>&1 | tail -20` 这种写法在前台超时后会被挂起
（进程状态 `T`），看上去像「编译卡死」，实际是被暂停了。要重定向到文件再看，
不要用管道接 `tail`。

首次构建要下 AGP + Kotlin 插件 + AndroidX，约 430 MB；缓存到 `~/.gradle` 后增量构建 10 秒内。

## 6. 装机验收（鸿蒙 4.2.0.213，API 31）

- `adb install` 会弹鸿蒙的「你确定要安装吗」，`packageinstaller` 窗口，确认按钮
  bounds `[698,885][1862,990]` —— 用 `uiautomator dump` 取，不要按截图比例猜坐标。
- 装完 `pm list packages org.w09.linux` → `package:org.w09.linux`。
- 界面三项全绿（Root 直接放行，这台机器 `su` 不弹框）。
- 桌面图标：左上角与 Dock 都正常，squircle 遮罩下内容不被裁。

## 7. 0.2.0：从「体检」到「能真的写完一张卡」

0.1.0 只证明「App 能在鸿蒙侧跑起来、能判对三件事」。0.2.0 把剩下的三步接上：

```
设备检查 → 选择存储卡 → 选择镜像 → 写入（dd + 进度 + 取消）→ 重建 GPT → 写 BCB → 完成
```

界面仍然是一页四卡，卡片内容随状态整块换。`render()` 是唯一的出口 —— 不做增量更新，
因为「取消 / 失败 / 重来」这些路径上，增量更新一定会留下脏状态。

### 7.1 判据比功能重要

写卡是 dd 到块设备，错了没有撤销。所以每一层都先想「什么情况下不该动手」：

| 判据 | 为什么 | 实现 |
|:--|:--|:--|
| 只认 `/sys/block/mmcblk*` | `sd*` / `dm-*` / `loop*` 都可能是内置存储或回环 | `Cards.scan()` |
| 排除与 `/` 同盘的设备 | 换了块板子、UFS 也叫 mmcblk 时也不能写 | 比对 `/proc/mounts` 的根设备 basename |
| 容量 ≥ 1 GiB | 排除零散的 `by-name` 条目 | `size <= 0` + 阈值 |
| 镜像 ≥ 512 MiB | `boot.img` 20 MB、`dtbo.img` 8 MB 也是 `.img`，写进卡里只会得到一张没有文件系统的卡 | `Images.MIN_BYTES` |
| 镜像估算体积 ≤ 卡容量 | 写一半 ENOSPC 比提前拒绝糟得多 | `Writer` 第 0 步 |
| 二次确认对话框 | 列出节点、型号、容量、镜像名，红字提示「整张卡的数据都会被覆盖」 | `confirmWrite()` |

### 7.2 四个实测出来的坑

**① SD 卡的 `removable` 是 0，不是 1。**
`/sys/block/mmcblk1/removable` 读出来是 `0` —— 鸿蒙的 mmc 控制器不把它报成可移除设备。
拿 `removable == 1` 当判据会漏掉真卡，而且是最坏的那种漏：列表是空的，用户以为没插卡。
改用 `/sys/block/mmcblk*` 前缀 + `device/name`（`SN512` 这种卡型号）来认。

**② `/sdcard` 有三个名字，`/data/local/tmp` 里有 38 个假镜像。**
`/sdcard`、`/storage/emulated/0`、`/storage/sdcard0` 是同一处，不做软链解析同一个文件会被列三遍。
更危险的是 `/data/local/tmp` 里躺着几十个 `boot.img` / `dtbo.img` / `recovery.img` ——
全是之前调试引导时 dump 出来的分区转储，全都是 `.img`。把它们混进「可写镜像」列表，
等于递给用户一把能刷砖的枪。现在只扫用户目录，并且 `readlink -f` 后再去重，再加 512 MiB 下限。

**③ toybox 的 dd 没有 `status=progress`。**
`dd: unknown status 'progress'`（Toybox 0.8.4）。所以进度条只能自己算：
App 侧读镜像 → 写进 `su` 的 stdin → 累计写出字节。好处是进度、速度、剩余时间都在手里，
还能取消；代价是**必须自己保证管道不死锁** —— dd 的 stderr 要有线程读，
不然 4 KB 缓冲一满，dd 就阻塞在写 stderr 上，整条流停住。

进度按**压缩侧已读字节**算，不按解压后的字节：`.img.xz` 解压后多大要解到底才知道，
而压缩文件大小是确定的。这样裸 `.img` 和压缩镜像都能用同一个进度条。

**④ 手打的 tar 丢 file capabilities。**
在设备上用静态 GNU tar 打包 rootfs 时没带 `--xattrs`，`security.capability` 全丢。
丢了的表现很隐蔽：`ping` / `sudo` / `newuidmap` 报 `Operation not permitted`，
看着像内核或 SELinux 的问题。`mk-cardimg.sh` 里按 Ubuntu 默认清单用 `setcap` 补回去。

### 7.3 写完之后还差两件事，不做就是半成品

**分区表要拉满。** 镜像按「刚好装下系统」做（8 GiB），卡是 476 GiB。dd 完的真实状态是
「卡头是镜像的 GPT，卡尾留着上一张卡的备份 GPT」—— 主备不一致，内核会判分区表损坏，
Linux 里可能连 `/dev/mmcblk0p1` 都不出现。所以写完之后必须重写主备两份 GPT：

```
LBA 0              保护性 MBR（原样）
LBA 1              主 GPT 头
LBA 2 .. 33        主分区数组
LBA n-1-32 .. n-2  备份分区数组
LBA n-1            备份 GPT 头
可用区间 [34, n-34]
```

改 `LastUsableLBA`、把最后一个分区的 `EndingLBA` 拉到卡尾，然后重算两个头 CRC + 数组 CRC，
再回读校验一遍。算法先在 2 GB 的测试镜像上用等价的 Python 实现跑通、`sgdisk -v` 确认
`No problems found`，再落到 Kotlin。

**文件系统要 resize2fs。** 分区拉满了，ext4 还是 8 GiB。镜像里预置
`dby-growroot.service`（`ConditionPathExists=!/etc/dby/growroot.done`，`After=local-fs.target`），
首启跑一次 `resize2fs` 就铺满整张卡。在线扩容（根已挂载）内核原生支持，不用卸载。

**swapfile 也得首启建。** 这是写卡时才暴露的一个洞：`/etc/fstab` 里有
`/swapfile none swap sw 0 0`，但打 rootfs 包时 `--exclude swapfile` 排掉了它 ——
**卡上有个指向不存在文件的 fstab 行**。后果是首启多一个 `swapfile.swap` failed 单元，
而且 6 GB 内存的机器全程没有 swap。不能打进镜像：2 GiB 的固定内容会把 8 GiB 的镜像塞满，
而 swap 该多大只取决于内存、跟卡无关。所以配 `dby-swapfile.service`，
`ConditionPathExists=!/swapfile`、`After=dby-growroot.service`（要空间，扩容前卡上只剩 1 GB 出头），
大小取 `MemTotal/2` 钳在 1~4 GiB，建完 `systemctl reset-failed swapfile.swap` 再拉起来
—— 不清失败态的话 `systemctl --failed` 会一直挂着红项，自检也会报。

另外两个 shell 细节值得记：`set -e` 下写 `[ -e X ] && exit 0`，条件为假时整条命令返回 1，
`set -e` 会当成失败把脚本杀掉 —— 判空必须写成 `if`。`growroot` 原来就是这写法，
只是被 unit 的 `ConditionPathExists` 遮住了，手动执行必炸。

### 7.4 GPT 那段最容易写错的地方

`ByteBuffer.wrap(arr, off, len)` 的**绝对索引是相对数组起点**，不是相对 `off`。
混用相对/绝对读写会把字段写到别处，而 CRC 又是自己算的、自洽的 ——
结果就是「校验全过、分区表全错」。统一用完整数组 + 显式偏移（`SECTOR + H_ALT_LBA`）。

### 7.5 为什么 xz 用纯 Java

鸿蒙没有 `xz`，只有 `gzip`。带一份静态 aarch64 `xz` 进来是另一条路，但那是又一个
「工具版本和内核期望不一致」的来源。`org.tukaani:xz` 是纯 Java 实现，100 KB，
直接把解压流喂给 dd —— `.img.xz` 与裸 `.img` 在写卡路径上是同一件事。

### 7.6 cache 里那个临时件：两边都要写，想要的属主相反

`Gpt` 要往设备的 LBA 1 / LBA n-1 写两段 512 字节的头，做法是 `dd if=<tmp> of=<dev> bs=512 seek=…`。
问题在于 `<tmp>` 是个「两边都要写」的文件：

| 谁写 | 怎么建 | 结果属主 | 另一方能不能写 |
|:--|:--|:--|:--|
| `dd if=<dev> of=<tmp>` | su 起 root | `root:0644` | App **不能**（EACCES） |
| `File.writeBytes()` | App 自己 | `u0_aXXX` | root 当然能 |

第一版只在最后 `tmp.delete()` 一次。App 删不掉 root 的文件（目录是 App 的、但文件不是它的），
返回值没人看，于是下一次 `writeAt()` 直接 `EACCES`。**而且崩在后台线程** ——
`Thread` 里抛的 `Error` 不会进 UI，症状是「进度到 100%，界面直接回到桌面」，
logcat 里才有一行 `java.lang.Error: FileNotFoundException: …/cache/gpt-work.bin`。

修法两件：

1. `cleanTmp(tmp)` —— App 删不掉就借 `su rm -f`；每次 `writeBytes` 之前、每次读完 tmp 之后都调。
2. `afterWrite()` 与 `w.run()` 全部包 `runCatching`，失败落 `lastError` 走失败态渲染
   （日志面板 + 重试入口）。后台线程不该有能力把进程打死。

同类坑还有一处：`Bcb.kt` 写 misc 前的临时文件也是 root 建的，同样处理。

### 7.7 第一次真正启动这张卡：三个洞，全是「写卡成功」看不见的

Write #3 三条 ✓ 之后我以为完事了。实际**只验证了写卡，没验证启动**。真按电源键，
机器起来、WiFi 连上、`ping 192.168.1.X` 通、但 **22 端口一个包都不回**，全网扫
1–1024 加十几个高位端口，**一个都没开**。

这个现象是**不可判定**的：鸿蒙锁屏也是「WiFi 通 + 零端口」，Linux 起来但 sshd 挂了
也是「WiFi 通 + 零端口」。当时试过用 EUI-64 地址区分（`fe80::3266:d0ff:fe7e:7b58`，
由 MAC `XX:XX:XX:XX:XX:XX` 推出）—— 不通，但这**不能证明不是 Linux**：
NetworkManager 对 WiFi 默认 `addr-gen-mode=stable-privacy`，实际拿到的是
`...:3266:d0ff:fefe:7b58`（`fefe` 不是 `fe7e`）。判据本身是错的。

**唯一能确定的是串口。** 进去第一屏就是 `root@matepad:~#`，`uname -r` =
`7.2.10-dby-w09` —— 卡早就启动成功了，只是 sshd 没活。

三个洞：

**(1) ssh host key 删了没重生 → sshd 直接退出。**
`mk-cardimg.sh` 里 `rm -f /etc/ssh/ssh_host_*` 是对的（host key 打进镜像等于把私钥
发给所有人），但 **Ubuntu 的 openssh-server 只在安装时的 postinst 跑一次
`ssh-keygen -A`，不是启动时**。删了不补：

```
sshd: no hostkeys available -- exiting
```

`/etc/ssh/` 下表里只剩 `moduli / ssh_config / sshd_config / ssh_import_id`，
`ssh_host_*_key` 一个没有 —— 一眼可判。修法是加 `dby-hostkeys.service`：
`ConditionPathExists=!/etc/ssh/ssh_host_ed25519_key` + `Before=ssh.service ssh.socket`。

**(2) `/root` 整个不在 rootfs 包里 → 没有 authorized_keys。**
`tar t` 数一下就知道：`^\./root/` **0 条**（`./home/` 在，但只有空目录）。
即使 sshd 起来了，root 也只能走密码登录 —— 平板上没键盘，等于进不去。
修法：建 `/root`（0700）+ `/root/.ssh/authorized_keys`（0600），公钥默认取
跑 sudo 那个用户的 ed25519（`--root-key` 可指定，`--no-root-key` 关闭）。
注意 `sudo` 之后 `$HOME` 是 root 的，得用 `SUDO_USER` 回查。

**(3) `fstab` 有 `/swapfile`，卡上没这个文件。**
打 rootfs 包时 `--exclude swapfile` 排掉了它，那行还在 ⇒ 首启一个 failed 的
`swapfile.swap` + 全程无 swap。修法见 §7.3 的 `dby-swapfile.service`。

手工补完这三个之后，实测全部到位：

| 项 | 实测 |
|:--|:--|
| 内核 | `7.2.10-dby-w09` |
| 根分区 | `124967675 (4k) blocks` = **476.7 GB**，`df` 470G / 3% |
| growroot 日志 | `dby-growroot: 已扩到 469.1G` |
| swapfile | `dby-swapfile: swapfile 3813M 就绪`，`Swap: 3.7Gi`（MemTotal 7.4G 的一半） |
| 桌面 | `sddm --autologin reykawn` → `startplasma-wayland` → `kwin_wayland` + `plasmashell`，session 1 on tty1 |
| 显示 | `card1-DSI-1` |
| 触摸 / 笔 | `Novatek N9Z Touchscreen` / `Novatek N9Z Stylus` + `DBY-W09 M-Pencil` |
| 声卡 | `card 0: DBYW09, device 0: MultiMedia1 (*)` |
| WiFi | `wlp1s0`（**不是 wlan0**）· `<SSID>` · 192.168.1.X |
| 自检 | **71 通过 / 0 失败 / 4 警告** |
| 唯一 failed 单元 | `dby-harmony-mount`（`f2fs: Structure needs cleaning`，鸿蒙 `/data` 脏，与写卡无关，既有状态） |

自检比现役系统的 74/0/2 少 3 项、多 2 个警告，原因都是「新卡没有历史数据」：
备份只在根分区上（卡坏会一起没）、还没有休眠记录。不是回归。

**教训写在这里**：判据里必须有「起来之后能连上」这一条。dd 成功、GPT 扩了、
BCB 写对了，三条全绿也说明不了卡能用。

### 7.8 验收

- 镜像：`mk-cardimg.sh` 从现役系统的 tar 包生成 8.0 GiB 卡镜像，`e2fsck -fn` 与 `sgdisk -v` 都过；
  注意 **`e2fsck` 不能对整张 img 跑**（会把 GPT 当文件系统读，报「超级块幻数有错」），
  必须挂回 loop 对分区节点查。
- GPT 扩展：2 GB 测试镜像上 `sgdisk -v` → `No problems found`，分区从 409566 拉到 4194270。
- 真机三轮，判据逐轮加严：

| 轮 | dd | GPT | BCB | 失败点 |
|:--|:--|:--|:--|:--|
| #1 | ✅ 2432 rec / 10200547328 B | ❌ 头 CRC 算错 | — | 「跳过 HeaderCRC32 那 4 字节」不是 CRC 恒等变换 |
| #2 | ✅ 21.9 MB/s | ✅ | — | dd 完成后闪退（§7.6，EACCES） |
| #3 | ✅ 21.4 MB/s | ✅ 末 LBA 999743454 | ✅ `boot-recovery` | — |

  Write #3 是写卡链路端到端通过的一轮：App 显示三条 ✓（镜像已写入 / 分区表已扩到卡尾 /
  下次开机进 Linux），根侧独立复核（不看 UI 自报）：`sgdisk --verify` = `No problems found`、
  `blkid p1` = `LINUX70ROOT ext4`、p1 = 999741407 sectors（476.7 GiB）、
  挂载后三个 itb 齐全（各 33 699 391 B / md5 `64aaf43f…`）、`/home` 2272 个条目 uid/gid 1000:1000。
- **启动验收（Write #3 的卡）**：见 §7.7 那张表。开机到桌面全通，首启三个 unit
  （growroot / swapfile / hostkeys）各司其职。

## 8. 0.3.0：账号、recovery 判据、以及差点发出去的隐私事故

这一节是 0.2.0 之后**方向性纠正**的记录。它推翻的不是某个函数，是「镜像从哪来」和
「谁的身份数据能跟着走」这两个前提。

### 8.1 为什么镜像必须从官方 rootfs 打

0.2.0 用的镜像是 `w09-live-2026-11-25.tar.zst` —— **现役系统的快照**。启动、运行、
三条检查都过，但审计其内容后发现它带着一整套设备身份数据：

| 位置 | 内容 |
|:--|:--|
| `/etc/passwd` | `reykawn:x:1000:1000:Reykawn:...` —— 用户名 + 真实姓名 |
| `/etc/shadow` | `reykawn:$y$j9T$Yjhz0RfYOWyWG…` —— yescrypt 哈希，可离线爆破 |
| `/root/.ssh/authorized_keys` | `ssh-ed25519 …`（作者本机公钥，非本仓库内容） |
| `/etc/NetworkManager/system-connections/` | `<SSID>.nmconnection` —— WiFi 密码明文 |
| `/var/lib/bluetooth/*/70:61:EE:…` | 笔的 LTK（蓝牙链路密钥） |
| `/etc/matepad/{wlan,bt,pen}-mac` | 三台设备的 MAC |
| `/var/lib/NetworkManager/secret_key` | 能解上面 WiFi 密码的密钥 |
| `/etc/sddm.conf.d/90-matepad-autologin.conf` | 自动登录到 `reykawn` |

**这不是「补几个文件」能收口的**，因为下一个 `--user` 又会带出新的东西。根因是
镜像来源错了：设计文档（PLAN-UBUNTU §4 第 3 层、DESIGN-INSTALLER §10.4）写得很清楚 ——

> 镜像里只放「我们自己的代码 + 官方 apt 包 + 一份清单」，**原厂数据和私有身份全部由
> 用户自己的机器在首启时供给**。安装器必须重写用户，否则首次启动就是个弱口令账户。

仓库里另有三个**官方源**做的底片（Debian 12 / Kubuntu 24.04 /
Ubuntu 24.04 GNOME，1842 / 1146 / 1644 个包）。

**定案**：镜像只从官方 rootfs 打。现役系统快照这条路废弃，产物改名
`w09-live-DO-NOT-SHIP.img.xz` 隔离存放，不进发布包。

### 8.2 账号怎么交给卡里那套系统

「App 里填账号」的技术难点只有一个：**怎么把字写进卡上的 ext4**。三条路：

| 方案 | 卡在哪 |
|:--|:--|
| 鸿蒙里 `mount -t ext4` 后写文件 | 华为的内核大概率没编 ext4，能不能挂是未知数 |
| 让 App 自己实现 ext4 写 | 为写三个字段实现一个文件系统，荒谬 |
| **写进 `misc` 的空白区** | 无 —— 裸块设备 dd 就完事，而且 App 本来就在写它的前 4 KB |

`misc` 2 MB，前 4 KB 归 BCB（实际只用到 32 字节），实测 4 KB 之后**全是零**。
载荷从 4096 开始：

```
DBYACCT1 <len 8位hex> <crc32 8位hex>\n
user=alice\n
host=matepad\n
password=...
```

带 CRC32 是因为 dd 到块设备没有回执，写完必须读回来自证。**首启取走、应用、立刻清零** ——
它只是过渡信使，不是存储。

这条路上有三个「不这么写就静默坏掉」的点：

1. **顺序**：BCB 那一步会把 misc 前 4 KB 清零，账号必须写在它**之后**。反了不会报错，
   首启只是没人建账号。
2. **`dd` 的 `conv=notrunc`**：`of=<文件>` 默认是 `O_TRUNC`，`seek=4096 count=79` 会把
   2 MB 的文件截成 4 KB。对块设备截断是空操作，所以 **这个 bug 只在对镜像文件测试时暴露** ——
   本机 harness 里就是这么抓到的。`Bcb.kt` / `Account.kt` / `Gpt.kt` 三处 seek 写统一带 `notrunc`。
3. **CRC 不能用 `cksum`**：`cksum` 的算法与 CRC-32 不同，对不上。纯 POSIX 工具算 CRC-32
   最省的办法是 `gzip -c file | tail -c 8 | od -An -tu4 -N4` —— gzip 尾部就是 CRC32(LE)。

### 8.3 首启接管 `dby-firstboot`

`ConditionPathExists=!/etc/dby/account.done`，`After=local-fs.target dby-growroot.service`，
`Before=display-manager.service`。

做五件事，缺一个用户就会看到一个坏系统：

1. `useradd -m -s /bin/bash -U`（已存在则只改密码）+ 逐组 `usermod -aG`
   （`sudo audio video input plugdev netdev bluetooth lpadmin scanner`，
   **每组先 `getent group` 判存在** —— `useradd -G 不存在的组` 会整个失败）。
2. `printf '%s:%s' user pass | chpasswd`。不能拼进命令行：密码里的空格、引号、`$` 都过不了 shell。
3. 主机名：`/etc/hostname` + `hostname` + `/etc/hosts` 的 `127.0.1.1` 行。
4. **改 `sddm` 的自动登录用户**。镜像若是从别处来的，`/etc/sddm.conf.d/` 里写着原主人的
   用户名；不改的话首次开机自动登录失败，落在一个空 greeter 上 —— 用户会以为系统坏了。
5. `passwd -l root`（root 保持锁定，日常用建出来的账号 + sudo，跟常规发行版一致）。

另外清理 `/etc/dby/account.placeholder` 记的构建期占位账号：名字不同就 `userdel`。
不清的话一台机器上会有两个 uid 1000，而占位那个的密码是打包时随手给的。

**没有载荷时的兜底**：说明这张卡不是经 App 写的（有人直接 dd 了镜像）。留一个
「没有任何账号能登」的系统不行，设弱口令更不行。做法是建 `dby` + **随机 10 位密码**，
写到 `/etc/dby/initial-password`（0600，就在卡上）并打到串口控制台 ——
把卡插到任何一台电脑上都能读出来，是唯一不依赖「能登录」的救援路径。

### 8.4 判据：recovery 里是不是我们的 U-Boot

刷 recovery 是唯一能把「变砖」变成「回鸿蒙」的动作，而**它失败的样子非常安静**：
刷完能开机、能进 Linux、一切正常，只是菜单里的 A/B 槽救砖入口不存在。等真需要救的时候
才发现没刷上，那就晚了。所以 App 必须能自己判。

难在：recovery 是 Android boot image（头 `ANDROID!`），我们的 U-Boot 被 gzip 压过
（`out/u-boot.bin.gz`）塞在 kernel 段里 —— **直接扫字符串什么也扫不到**
（`strings | grep -i "microSD card"` 在真机上零命中，我一开始就这么白试了一次）。

算法：把前 4 MB 读出来，找 gzip 魔数 `1f 8b 08`（不解析 `ANDROID!` 头 —— v0–v4 四种布局不同，
而 gzip 魔数只有一种含义），从那里 `GZIPInputStream`，在解压结果里找两个串：

- `U-Boot 20xx.xx` ⇒ 这一段是 U-Boot，不是原厂 Linux 内核
- `/dby-w09-kubuntu.itb` ⇒ 是**我们编的**那个（环境变量 `boot_main` 在里面）

真机实测（`/dev/disk/by-partlabel/recovery`，96 MiB 分区）：gzip 在偏移 4096，
解出 1 555 872 字节，两个串都在，版本 `2026.10`、编译时间 `Nov 25 2026 - 07:41:34 +0800`。

**一个正则坑**：第一个 `U-Boot 20` 命中是 rodata 里的版本号常量，后面紧跟 `\u0000`。
而 `\s` **不包含 NUL**，`[^\s(]*` 会跨过几个字符串抓到垃圾（实测抓出 2.4 KB 的乱码，
"编译时间" 那组直接匹配到 10 KB 外）。必须写成 `[0-9A-Za-z.\-]*`，括号那段再加 `[^)\u0000\n]`。

三种结果互斥：OURS（绿）/ 原厂（赭，提示「写卡不受影响，但救砖入口没有」）/ 判不出来（灰）。

### 8.5 本机 harness：不碰真机就能验的东西

账号载荷的字节级兼容（Kotlin 编码 ↔ shell 解析）不该靠真机试。做法：把 `dby-firstboot`
里 `/etc/` 与 `/run/` 前缀换成 `$R`、`MISC` 换成 env、块设备检查放宽成普通文件，
用一圈 shim（`useradd` / `chpasswd` / `id` / `getent` …）记录动作。
用例与结果：

| 用例 | 期望 | 实测 |
|:--|:--|:--|
| `alice` / `Test12345` | 建用户、七组、改名、删占位、清零 | ✅ |
| `bob_99` / `a b=c!@#$%^&*()_+~` | 密码原样到达 `chpasswd` | ✅（`od -c` 逐字节核） |
| 3 字节用户名 / 1 字符主机名 | 不崩 | ✅ |
| 全零 misc（无载荷） | 建 `dby` + 随机密码文件 | ✅ |
| 载荷头被改坏 | 走兜底 | ✅ |
| 载荷体被改坏（CRC 不符） | rc=1、响亮报错、**不落地、不清零**（下次开机重试） | ✅ |
| 清零后 misc 总长 | 仍是 2 MiB（`notrunc` 生效） | ✅ 一开始 **4176 字节**，就是在这里抓到的 |

## 9. 还缺的

1. **镜像校验**：如果镜像旁边有 `.sha256` 就写前校验一遍。8 GB 哈希 30 秒，属于「可选但值」。
2. **设备数据随卡带过去**：固件在 itb 的 initramfs 里（29 MB），App 不需要单独拷；
   但 `/etc/matepad/wlan-mac`、笔的 LTK 这类身份数据现在靠首启 `dby-device-setup` 现采。
3. **纯净镜像**：现在用的是官方 Kubuntu 24.04 底片（1146 包），已经干净；
   但发布链第 5 步（debootstrap + chroot 装 L0/L1/L2）还没做完，那一版才能压到可分发大小。
4. **payload 分发**：App 里不带镜像（3.1 GB 塞不进 assets），走「插卡前把 `.img.xz` 放
   `/sdcard/Download`」这条路。要么边下边写，要么按 §9.3 缩到能塞进包。
5. **App 该验一下「起来能连」**：现在 App 只能做到写完之后回读 GPT + BCB + 账号载荷自证。
   真正的判据要等卡启动后从设备侧回报，方向是首启写 marker 到 `/etc/dby/firstboot.ok`。
6. **0.3.0 的 UI 还没有真机截图**：这一版加了「账号」一节和「U-Boot」一行，
   只在模拟器/编译层面验过，等设备切回鸿蒙后补。

