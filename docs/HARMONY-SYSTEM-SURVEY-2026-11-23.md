# 鸿蒙系统全盘剖析（DBY-W09，2026-11-23）

目的：把「鸿蒙那边有什么、哪些值得搬到 Linux」一次看清，而不是逐个猜。
本轮的突破不是某个功能，而是**拿到了全部分区的读取能力**——之后所有剖析
都不需要重启进鸿蒙。

---

## 1. 方法论：在 Linux 里直接读鸿蒙全部系统分区

### 1.1 为什么可行

只有 `/data`（userdata）做了 FBE 加密。`system`/`vendor`/`odm`/`hw_product`/`cust`
都是**明文 erofs**，而且全部位于 `/dev/sda37` 这个 7.2 GB 的 Android super 动态分区内。

### 1.2 super 怎么拆

super 里的逻辑分区由 liblp metadata 描述。本机实测：

| 项 | 值 |
|---|---|
| metadata slot 0 | `/dev/sda37` 偏移 **0x3000** |
| metadata slot 1 | 偏移 **0x13000** |
| header magic | `0x414C5030`（"PLA0"），ver **10.0**，header_size **128** |
| geometry | offset 0，magic `0x616c4467`（"gDla"），`metadata_max_size=65536`，`slot_count=1`，`logical_block_size=4096` |

> 注意两处容易踩的坑：
> 1. 表描述符（partitions/extents/groups/block_devices）在 **header 内部**偏移
>    80/92/104/116，**不在 tables 区开头**。放错位置会读出 `num=28005` 这种荒谬值。
> 2. `super_lp.bin`（本地留的那份 128 KB）**只有两份 geometry，没有 metadata**，
>    0x3000 处全 0。真正可用的 metadata 必须从 `/dev/sda37` 现读。

### 1.3 分区表（实测）

| 逻辑分区 | 大小 | super 内起始扇区 |
|---|---|---|
| system | 3416 MB | 4096 |
| hw_product | 2296 MB | 7000064 |
| vendor | 918 MB | 11882496 |
| odm | 616 MB | 13762560 |
| cust | 88 MB | 11702272 |

super 之外还有独立 erofs 分区：`preload`(1.4G, sda39)、`version`(576M, sda38)、
`patch`(256M, sda30)、`preas`(296M, sda35)、`preavs`(32M, sda36)。

### 1.4 工具

`dist/dby-hm-mount.sh`（已部署 `/usr/local/sbin/`）：

```sh
dby-hm-mount.sh --table    # 只打印分区表
dby-hm-mount.sh            # 全部只读挂到 /mnt/hm
dby-hm-mount.sh --umount   # 卸载并释放 loop
```

全部 `losetup -r` + `mount -o ro`，不写用户数据。metadata 位置是动态解析的
（依次试 0x3000 / 0x1000 / 0x11288），不是硬编码。

---

## 2. 逐子系统剖析

### 2.1 触摸 / 手写笔

- **触摸 IC 固件不在文件系统里。** `/odm/etc/firmware/ts/` 只有另外两个
  `libtsa_v1.so`、`libtsaprmt_v1.so`（与本地已有的一致），**没有任何 .bin**。
  `aptouch_daemon` 里的 `/chip_prod/etc/firmware/ts/`、`/odm/etc/firmware/ts/`
  两个路径都不存在固件文件。
- 这条**彻底确认**了之前的判断：峰位解算与边缘补偿跑在 IC 内部，
  主机侧拿不到，也不可能从 so 里逆出来。**不要再回头挖这条路。**
- `vendor/lib64/hw/vendor.huawei.hardware.tp@1.0-impl.so` 是触摸 HAL 的壳，
  实际算法在 `libtsa`，已在上位文档 `HARMONY-TSA-DECODED.md` 解完。

### 2.2 音频

| 项 | 实测 |
|---|---|
| HAL | `audio.primary.kona.so` + `android.hardware.audio@2.0/4.0/5.0/6.0-impl` + `audio.effect@*` |
| 路径定义 | `/vendor/etc/mixer_paths.xml` **1208 个 `<path>`**，另有两份 qrd/cdp 变体 |
| 校准库 | `/vendor/etc/acdbdata/{MTP,QRD}/`：`*_Speaker_cal.acdb`(543K/553K)、`*_Handset_cal.acdb`(1.2M)、`*_Headset_cal.acdb`、`*_Bluetooth_cal.acdb`、`*_Hdmi_cal.acdb` |
| **按功放分支的四套配置** | `/odm/etc/acdbdata/{dby_nxp, dby_awinic, dby_cs, dby_customize}/`，每套含 `audio_platform_info_qrd.xml`(43K)、`mixer_paths_qrd.xml`(129~138K)、`ce/`、`normal/` |
| 音效链 | `audio_effects.xml`：bundle / reverb / visualizer / downmix / **loudness_enhancer**(libldnhncr) / **dynamics_processing**(libdynproc) / offload |
| 语音音效 | `/odm/etc/hvs/`：`hvs_config.xml`、`hrtfConfig.bin`（HRTF 空间音频）、`reverbConfig.bin`；`/odm/etc/avs/model.bin` |

**几个要点：**

1. `dby_*` 四个目录说明**同一机型存在多种功放 BOM**（NXP / 艾为 / Cirrus /
   自定义），鸿蒙按实际硬件选一套。`ce` 与 `normal` 是两套认证版本。
2. `mixer_paths.xml` 里有 `speaker-and-display-port`、`speaker-and-display-port1`
   —— 这就是 **DP Alt Mode 的音频路径**。svesnav 的 DP 音频就是照抄这几条。
3. ACDB 是**高通的闭源校准格式**，Linux 侧没有加载器，数据本身搬不过去；
   但里面的**喇叭保护阈值与限幅参数**是"知识"，可以指导我们自己的保护设置。
4. **我们的音频 dmesg 有持续报错**（本轮顺手发现，非鸿蒙侧问题）：

```
wcd938x_codec: Impedance detect ramp error, c1=0, x1=0x0     × 3
wcd938x_codec: ASoC error (-16): soc_component_read_no_lock() reg 0x00003125  × 2
qcom-soundwire 3210000: din-ports (0) mismatch with controller (1)
```

   阻抗检测（耳机检测）在未插入时失败属常见；但 `reg 0x3125` 读失败（-EBUSY）
   值得单独查一次，可能与 SLPI/ADSP 的音频通路时序有关。

**自我更正**：本轮一度把 SoundWire 上的 `0217:010d` 判成 CS35L41 功放，这是
**错的**。内核 `wcd938x-sdw.c:1228` 写明 `SDW_SLAVE_ENTRY(0x0217, 0x10d, 0)`，
那两个从设备就是 **WCD9380 的 RX/TX**。i2c 上也没有任何功放（`15-0043` 是
fsa4480，USB-C 音频开关）。**本机没有可识别的独立智能功放**，不要照这条去改 DTS。

### 2.3 显示与色彩

`vendor.huawei.hardware.hwdisplay.displayengine@1.2-impl.so`（988 KB）里：

- `DisplayEngine_AiHdr`、`DISPLAY_STATUS_DATA_TYPE_HDR10` / `DOLBY`
- `ColorCastCompensateFw{Init,Proc,SetParam,Deinit}` —— **色偏补偿固件算法**
- `ColorModeDemura` —— **面板均匀性（mura）校正**
- `ContrastFw{Proc,SetParam}` —— 对比度
- `BRIGHTNESS_LUT` / `engine_brightness_lut` —— 亮度查找表
- 参数路径 `/data/vendor/cota/para/display/effect/displayengine/ColorCastCota_AnnaElsa/colorcast_cota.xml`

`/odm/etc/display/effect/` 有逐机参数目录（另附 README.md）。

**判断**：算法闭源、参数逐机标定（Demura 尤其依赖每块面板的测量数据），
**不可移植**。能借鉴的只有"分档亮度曲线"的思路——而我们已经通过
`nightcolor` + 自动亮度做了近似。

### 2.4 性能调度

- `vendor.huawei.hardware.iawareperf@1.0-impl.so` → `uniPerfEvent` / `uniPerfSetConfig`，
  后端 `libiawareperf_server.so`
- `iawareperfpolicy` → `SetOnDemandBoostPolicy`
- `hwsched@1.0-impl.so` → `GameCenter DynamicAISched`（游戏动态 AI 调频）、
  `[SlidResMng] read slide scene xml`（**滑动场景提频**）
- 全部走 HIDL/Binder，Android 框架专用，**不可移植**。

值得偷的一个思路：**滑动场景单独一档提频**。Linux 侧可以用
`power-profiles-daemon` + 输入事件触发临时 boost，成本很低。

### 2.5 温控与充电（本轮最实在的可移植项）

- `/vendor/etc/thermal-engine.conf` **是空的**（"File empty by default"），
  真正的策略在别处。
- `/vendor/etc/power/bms_thermal.json` 有完整档位表：

```json
"temp_level": { "table": [
  [37000, 39000, 2000],
  [39000, 41000, 2000],
  [41000, 43000, 2000],
  [43000, 45000, 2000],
  [45000, 99000, 2000] ] }          // 单位毫摄氏度，37/39/41/43/45 °C 五档
"current_limit": { "wcurrent_5v": { "prefix": "dcp 0#", "limit": [2000,2000,2000,2000,2000] } }
```

  即：**按 `system_h` 传感器温度分五档限制充电电流**，每档 2 °C 迟滞。
- 另有 `bms_thermal.rc`、`init.huawei.thermal.rc`、`charger_fstab`。

**这是我们真正缺的**：Linux 侧目前只有 `limit_pct`（充电上限），**没有温度
分档降流**。夏天边充边用很容易把电池顶到 45 °C 以上。这套阈值是华为按
这块电池标定的，**可以直接翻译成 Linux 的 thermal zone + charge current 限流**。

### 2.6 相机

- `camera.qcom.so` + `com.qti.chi.override.so`（CHI 是高通闭源相机架构）
  + `vendor.huawei.hardware.camera.factory@1.0/1.1-impl.so`
- `/odm/etc/camera/hwbeauty/` —— 美颜参数
- `CameraFactoryService.so`、`facerecognize.qcom.so`
- 传感器 i2c 实测：`ov13b10`（主摄）、`hi846`（副摄）、`dw9714`（对焦马达）

**不可移植**：CHI 是闭源框架，参数绑定 ISP 固件。我们已经用 libcamera 打通了
全链路，功能上不缺。

### 2.7 传感器与无线

- `/vendor/etc/flp.conf`（低功耗定位）、`sensorhub` 相关
- `/vendor/etc/airoha_config` —— **Airoha 蓝牙音频芯片配置**（我们的是 QCA6390，
  这套不适用）
- `vendor.huawei.hardware.wifi@1.3-impl.so`、`vendor.qti.hardware.btconfigstore@1.0/2.0`

无新增可移植项（我们的 WiFi/BT 已自足）。

### 2.8 键盘

`HwBluetoothPencilManager.apk` 的 dex 里实际大半是键盘逻辑：
`HwKeyboardController`、`KeyboardMouseCrossManager`、`parseCoopKeyboardInfo`、
`onMagneticStateChanged: not keyboard/pencil magnetic event`、`IPeripheralsCrossingRequest/Notify`。

这是华为私有的「外设协同」AIDL 协议（含磁吸事件区分笔/键盘、协同信息查询、
电量与充电状态），**不是标准 HID**。对磁吸键盘没有帮助——那条路卡在 BlueZ
`hog-lib.c: ccc_read_cb()` 读 CCC 失败就放弃，**答案在 BlueZ 补丁，不在鸿蒙。**

---

## 3. 可移植性评级

| 项 | 鸿蒙侧形态 | 可否移植 | 价值 |
|---|---|---|---|
| **充电温度分档降流** | `bms_thermal.json` 五档阈值 | **✅ 纯参数，可直译** | **高**（电池寿命/安全） |
| mixer_paths 音频路径 | 1208 条 XML | ✅ 可对照补全（尤其 DP） | 中（DP 音频已有） |
| 喇叭保护/限幅策略 | `*_Speaker_cal.acdb` 内的阈值 | ⚠️ 数据要高通加载器；阈值可手工参考 | 中 |
| 笔侧键 | 驱动零支持（我方缺口） | 待实测（蓝牙报文/面板帧） | 高（若解出） |
| 滑动场景提频 | `SlidResMng` + uniPerf | ⚠️ 机制不可搬，思路可自研 | 中 |
| ACDB 音效校准 | 高通 `.acdb` | ❌ 无 Linux 加载器 | — |
| AiHdr / Demura / 色偏补偿 | 闭源 so + 逐机标定 | ❌ | — |
| Camera CHI | 闭源框架 | ❌ | — |
| iawareperf / hwsched | HIDL + Binder | ❌ | — |
| 触摸固件算法 | **不在文件系统内** | ❌ 物理拿不到 | — |
| 键盘协同协议 | 私有 AIDL | ❌ 与标准 HID 无关 | — |

---

## 4. 结论：真正值得动手的三件

1. **充电温度分档降流**（唯一"纯参数、零风险、收益明确"的项）
   把 `bms_thermal.json` 的五档阈值翻译成 Linux 侧的 thermal zone 策略，
   按电池/整机温度限制输入电流。需要确认我们的充电驱动支持动态限流
   （`limit_pct` 之外是否有 `input_current_limit`）。

2. **笔侧键**（唯一"真实功能缺口"）
   驱动完全不发 `BTN_STYLUS`。数据来源两条（蓝牙 `0x55` 尾部 6 字节 /
   面板帧尾部 75 字节）都还没采到真笔数据。工具 `pen-rawcap.py` /
   `pen-rawanalyze.py` 已就位，采一次 15 秒即可定性。

3. **查音频 `reg 0x3125` 读失败**
   不是鸿蒙侧的事，但顺手发现的。`-EBUSY` 读 WCD938x 寄存器，可能是
   SLPI 与 codec 抢同一路 SoundWire 的时序问题，值得单独看一眼。

明确**不要**再投入的：触摸边缘补偿（固件里）、ACDB 音效、AiHdr/Demura、
Camera CHI、键盘协同协议。
