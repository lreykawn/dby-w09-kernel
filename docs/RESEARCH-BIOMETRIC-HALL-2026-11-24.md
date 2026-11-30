# 生物识别 / 定位 / NFC / 霍尔：定性结论（2026-11-24）

一次性结掉 #10 #11 #12 #14。
方法：鸿蒙分区只读挂载（`/mnt/hm`）+ 本机 i2c 实测 + 本机 dts 对照。**没有让用户做任何动作。**

---

## 1. 指纹 —— 没有硬件，已判死

鸿蒙 `/odm/etc/init/init.odm.rc` 的 `on boot` 段里，无条件一行：

```rc
#add for fingerprint
    setprop ro.odm.config.disable_fp true
```

不是条件判断，不是机型分支，就是这个 SKU 直接关掉。

其余证据一致：

| 证据 | 结果 |
|---|---|
| 我们内核 | 无 `/dev/fingerprint`，无 fpc/goodix 模块 |
| 指纹 HAL | `vendor.huawei.hardware.biometrics.fingerprint@2.2-service` + `fingerprint.qcom.so` + `lib_fpc_tac_shared.so` → **FPC 走 QSEE TAC**（算法在 TEE 里），数据存 `/data/vendor_de/0/fpdata/global.db` |
| `/odm/etc/fingerprint/config_default.json` | 全是 `ud_*`（**屏下**指纹）默认值，`yaml_description: "base config file, modify by lengxuntai 00294297 on 2022.4.1"` —— 通用模板，不是本机标定 |
| `spi14.0` | `spi:n9z-spi` 是触摸，不是指纹 |
| i2c 3/11/15 | 0x50–0x5f 全无响应 |
| `/odm/etc/prop/local.prop` | 无任何指纹相关属性（对比：人脸有 `face_recognition=true`） |

**结论：DBY-W09（WiFi 版）无指纹硬件。** 不是"缺驱动"，是"没有那个东西"。
FPC + TEE 这条链即使有硬件也搬不动（算法在 TrustZone 里，签名绑华为 key）。

---

## 2. 人脸 —— 有，2D，走前摄

`/odm/etc/prop/local.prop`：

```properties
ro.odm.config.support_face_mode=0     # 0 = 2D（RGB），1 才是 3D 结构光
ro.odm.config.face_recognition=true   # 明确启用
persist.vendor.radio.no_modem=1       # WiFi 版，无蜂窝
```

配套件：`hwfacerecognize@1.1-service`（`on property:ro.odm.config.face_recognition=true → start`）、
`libFace3DTA.so` / `libFace3D_hlos.so` / `libface3d_dev.so`（通用代码，本机走 2D 分支）、
`/vendor/etc/face3d/qcnn_concat_file_model-0324_2_encrypted`（9.4 MB QCNN 模型，加密）。

**鸿蒙的做法**：前摄抓 RGB → QCNN 推理 → 活体判断 → TEE 里比对模板。

**Linux 侧可行的等价物**：`howdy`（PAM 模块，普通 RGB 摄像头 + 深度学习，红外版是 Windows Hello 风格）。
我们前摄链路已经通了（PARITY 里"摄像头全链路"），所以这一项**技术上可做**。

但说清楚三件事：
1. 2D 人脸解锁的防伪强度低于指纹，`howdy` 官方也建议搭配密码双因素。
2 `howdy` 要装 dlib/onnx 依赖，模型另下，包不小。
3. 这不是"补齐硬件"，是"新增一个可选登录方式"。

**结论：有硬件、可实现、但属于可选功能，不是缺陷。**

---

## 3. GPS / GNSS —— 未定，且不建议追

鸿蒙侧有两条 GNSS 通路（BSP 通用件）：

```
/vendor/bin/hw/android.hardware.gnss@2.0-service-airoha     ← Airoha 独立 GNSS
/vendor/bin/hw/android.hardware.gnss@2.1-service-qti        ← 高通内置
/vendor/bin/airoha/gnss_config{,_tcxo}.bin, gnss_demo{,_tcxo}.bin
/vendor/etc/{gps.conf, flp.conf, gnss_antenna_info.conf}
/vendor/etc/permissions/android.hardware.location.gps.xml
```

但**没有一条本机专属证据**：

| 判据 | 结果 |
|---|---|
| 本机属性（local.prop） | 无任何 GPS/GNSS 相关行（对比人脸/显示都有） |
| 我们内核 | 无 `/dev/gnss*`、无 `ttyHS*`（只有 `/dev/ttyGS0` = USB gadget） |
| dmesg | 无 gnss / airoha / ttyHS 记录 |
| `gnss_antenna_info.conf` | 纯注释模板，没有本机的天线参数 |

`android.hardware.location.gps.xml` 和 Airoha HAL 在 MTP/QRD 参考板上都有，属 BSP 标配，
**不能据此认定有硬件**。

**结论：未定。** 要定只能拿鸿蒙 DTB 看有没有 `gnss` 节点 —— 而 super 里只有
system/hw_product/cust/vendor/odm 五个逻辑分区，**没有 boot/dtbo**，DTB 拿不到（见下）。
即便有，WiFi 版平板 GPS 的实际用途只有离线定位与时间同步，收益很低。**优先级降到最低。**

> 顺带记一个事实：`lsblk` 全盘 40 个分区里没有 `boot`、没有 `dtbo`、没有 `vendor_boot`。
> 鸿蒙的 kernel/DTB 不在这些可读分区里 —— 这是以后再想"拿鸿蒙 dts"时的前提。

---

## 4. NFC —— 没有

| 判据 | 结果 |
|---|---|
| i2c 0x08（ST SN100 标准地址） | bus 3 / 11 / 15 全 `Read failed` |
| 我们内核 | 无 `/dev/nfc*`、无 nq-nci/pn5xx 驱动 |
| 本机属性 | 无 NFC 相关 |
| 鸿蒙侧 | `libnfc-{mtp,qrd}-SN100.conf`、`nfc@1.2-service.{st,huawei}`、`nfceraseese` 全是 BSP 通用；`nfc@1.2-service.huawei` 的 rc 里 **`disabled`** |

**结论：无 NFC 硬件。判死。**

---

## 5. 霍尔 —— 已经在跑，只有一个已知断点

`/proc/bus/input/devices`：

```
N: Name="hall-lid"
P: Phys=gpio-keys/input0
S: Sysfs=/devices/platform/hall-lid/input/input4
B: EV=21        (EV_SYN | EV_SW)
B: SW=1         (SW_LID)
```

dts（`board.dts:1633-1650`）：

```dts
/* hall0 already activates near 45 degrees: blanking starts half closed.
 * hall2 also detects the pen, so it must not drive lid blanking. */
hall-lid {
	compatible = "gpio-keys";
	switch-lid {
		gpios = <&tlmm 113 GPIO_ACTIVE_LOW>;
		linux,input-type = <EV_SW>;
		linux,code = <SW_LID>;
		debounce-interval = <200>;
	};
};
```

实测 `EVIOCGSW`：`SW bitmap = 0x0`（盖子开着）—— **极性正确**。

`dmesg` 里 `hall-lid` 早就在 probe，不需要任何动作。合盖 → SW_LID=1 → libinput/logind 处理。

### 5.1 唯一断点：磁吸键盘吸附检测

dts 注释自己写着：

> 这里原本有个 `hall-probe` gpio-keys 节点，把 gpio121 报成 SW_KEYPAD_SLIDE、gpio23 报成 SW_DOCK。
> 现在这两个脚归 mt5727 所有（它靠这两个霍尔决定给键盘线圈还是笔线圈供电），
> 一个 GPIO 不能同时被 gpio-keys 和充电驱动 request，所以整节点撤掉。
> 副作用：matepad-typing-watch 依赖的 SW_DOCK 事件没有了。

实测确认断点：`matepad-typing-watch` 在找名为 `matepad-keyboard-dock` 的设备读 `SW_TABLET_MODE`，
**这个设备不存在**，所以 `/run/matepad-dock` 永远写 `undocked`。

而霍尔状态其实**读得到**，在 mt5727 的 sysfs 里：

```
/sys/bus/i2c/devices/3-002b/tx_status
  hall_keyboard: 0
  hall_pen: 0
  coil: keyboard
```

**为什么不现在改**：用户没有磁吸键盘（键盘是唯一硬缺口，见 `RESEARCH-SM8250-PEER`），
改了也无法验证，而**误判成 docked 会导致虚拟键盘不弹**——这是用户能立刻感知的坏体验。
等键盘真通了再改，改动就三行：轮询 `tx_status` 里的 `hall_keyboard`，为 1 时写 `docked`。

---

## 6. 汇总

| 项 | 硬件 | 鸿蒙 | 我们 | 判定 |
|---|---|---|---|---|
| 指纹 | ❌ 无（`disable_fp true`） | 有 HAL（FPC+TEE） | 无 | **判死** |
| 人脸 | ✅ 前摄 + 2D | QCNN 2D 识别 | 前摄可用 | **可选：howdy** |
| GPS | ❓ 未定 | Airoha/QTI HAL（疑 BSP 通用） | 无 | **待定，优先级最低** |
| NFC | ❌ 无（i2c 0x08 全静默） | HAL `disabled` | 无 | **判死** |
| 霍尔（合盖） | ✅ | ✅ | ✅ `hall-lid` / SW_LID | **已完成** |
| 霍尔（键盘吸附） | ✅（走 mt5727） | ✅ | ⚪ 断在 SW_DOCK 撤节点 | 记录，等键盘 |
| 振动 | ✅ ERM / GPIO 72 | ✅ | ✅ `dby-vibra` | **已完成**（见 `RESEARCH-VIBRA-2026-11-24.md`） |
