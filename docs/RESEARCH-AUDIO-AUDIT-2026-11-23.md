# 音频审计：我们现在的实现是不是最优（DBY-W09，2026-11-23）

> **结论（23:55 实机复测后修订）：外放这条链已经到底了，除了一项——功放 DSP 里的
> speaker protection 没加载。其余三条"缺失"都是通路问题，不是音质问题。**
>
> **同时纠正本文件 23:43 初版的错误判断**：我当时担心四喇叭 slot 映射
> `{0,1,0,1}` 会左右混叠，并建议改成 `{0,0,1,1}`。**实测证明现在的映射是对的，
> `{0,0,1,1}` 反而会错。** 详见 §3。

---

## 1. 实测数据（2026-11-23 23:45–23:55，root@192.168.1.X）

### 1.1 两条播放路径的真实协商结果

| 路径 | 命令 | 协商结果 |
|---|---|---|
| PipeWire（日常） | `pw-play /tmp/tone.wav` | **S16_LE / 4 ch / 48000 / MMAP_INTERLEAVED**，period 480 / buf 3840 |
| ALSA 直连 | `aplay -D hw:0,1 tone.wav` | S16_LE / **2 ch** / 48000 / RW_INTERLEAVED |

- 播放 PCM 是 **`card0 pcm1p`（MultiMedia2）**，不是 pcm0p（MM1 在此内核是 TX-only）。
- PipeWire sink 属性实测：`audio.channels="4"`、`audio.format="S16LE"`、
  `audio.position="FL,FR,RL,RR"`、`audio.rate="48000"`
  ⇒ **`51-dby-s16.lua` 确实生效了**（该文件不在 `/etc/pipewire`，规则来自
  `/usr/share/wireplumber` 或 bundle，节点名匹配
  `alsa_output.platform-sound.HiFi__hw_DBYW09_1__sink`）。
- 也就是说 **4 通道 TDM 是真的跑起来的**，只是直连 `aplay` 时上层给 2 通道。

### 1.2 播放瞬间的功放寄存器（关键证据）

```
amp0 (0x34): 26=0030 61=027c 22=047c
amp1 (0x35): 26=1031 61=027c 22=047c
amp2 (0x36): 26=2030 61=027c 22=047c   ← 从 2032 被改成 2030
amp3 (0x37): 26=3021 61=027c 22=047c   ← 从 3023 被改成 3021
```

- **`0x26` 低 4 位 = 该功放听的 TDM slot**，播放时 amp2/amp3 被 `apply_orientation()`
  从 2/3 拉到 0/1，**证明内置映射 `{0,1,0,1}` 真实生效**（不是纸面配置）。
- 停止播放后回到 `0030/1031/2032/3023`——这是厂商 `INIT_CHIP` 的原值，
  即 `MMI_POWER_OFF` 会把它写回。
- `0x61 = 0x027c` = **11 dB**，确认在用 MMI 档。
- `0x22 = 0x047c` = TDM 配置（与 `qcom,tdm-*` 那组属性对应）。

### 1.3 四路麦克风

`arecord -D hw:0,0 -c4 -r48000 -d1` → 4 ch / 48000 帧，峰值 **[121, 112, 138, 89]**
（环境噪声下，与历史 120/130/130/137 一致）。四路都在。

### 1.4 顺手看到的两件事

- **`wcd9380-codec: Bus clash detected` 十几条 + `Reached MAX_RETRY on alert read`**，
  但时间戳全在**开机后 12.7–13.0 秒**，之后不再出现 ⇒ 是初始化阶段 SLPI/ADSP 与
  Linux 抢 SoundWire 的一次性冲突，不是播放期问题。仍需留意。
- **系统音量只有 5%**（`wpctl get-volume 60` → `Volume: 0.05`）。
  外放"声音小"如果还有这种印象，先看这个，不要怀疑驱动。
- 另有一个独立实例 `pipewire -c filter-chain.conf`（PID 2554）在跑，但它**没有创建
  任何节点**（`wpctl status` 里看不到），等于空转，无害可清。

---

## 2. 【已推翻】所谓"ACDB 213 保护算法没加载" —— 三个判断全错

本节初版说「ACDB ID 213 的 speaker protection 算法容器（543 KB）一点没灌，
功放 CoolFlux DSP 处于裸配置」。**把鸿蒙侧文件真拷出来解析后，这条完全站不住。**
证据见 `harmony/HARMONY-ACDB-VERDICT-2026-11-23.md`，这里只留结论。

**错误 1：543 KB 那个文件不对。** `MTP_Speaker_cal.acdb`(555,900 B)、
`QRD_Speaker_cal.acdb` 是 `/vendor/etc/acdbdata/` 下的高通**参考板**样例。
本机实际加载的是 `/odm/etc/acdbdata/dby_nxp/normal/Speaker_cal.acdb`（784,165 B，
2021-04-23 构建，`SWPNAME=S.M.8250.LA.1...`）。

**错误 2：它是 ADSP 的音量/增益查找表，不是喇叭保护。**
magic `QCMSNDDB` + `AVDB`（Audio Voice DataBase）。40+ 个 tag 全是
`AFE LUT0` / `AVOLLUT0` / `DPROPLUT` / `AGIILUT0` / `ASTILUT0` / `LSMILUT0` /
`AVP3LUT0` / `EVP3LUT0` —— AFE、音量阶梯、设备属性的 LUT。
全文件 grep `PROT` / `thermal` / `EXCURSION` / `IMPED` **零命中**。
它是 q6 ADSP 用来查音量档的；我们的音量由 ALSA/PipeWire 在软件里算，**效果等价**。

**错误 3：功放里根本没有跑算法的实体，而且是厂商自己关的。**
厂商 `tfa9874_*.xml` 的 `POWER_ON_*` 序列明确写：

```
0x00, 0x0010, 0x0010    # bit4 DSP_RESET = 1
0x00, 0x0008, 0x0008    # bit3 CFE       = 1
```

实测播放时四颗功放全是 `0x00 = 0x0018`（bit3+bit4 同时置位）
⇒ **CoolFlux DSP 停在复位、算法旁路，纯 D 类直通放大**。
我们的 `matepad_tfa9874.c` 逐字节照抄这段序列，状态一模一样。

**顺带纠正「用工厂测试场景放音乐」这个说法。**
`MMI_POWER_ON_SPK_ALL` 的 `<!--for mmi test -->` 只是 path 的注释；
`dby_user_defined_scene.xml` 里 id=5 `output_device=smartpa` 自己的
`smartpa_l_on_path` **也是 `MMI_POWER_ON_SPK_ALL`**。path 层面这就是唯一的外放
上电序列（`POWER_ON_L` 是 17 dB 通话档、`AT_*` 是产线 AT 档）。
华为和我们用的是同一条。所谓"normal 场景"指的是 ADSP 侧的 `algo_scene`
（`SMARTPA_MUSIC` vs `SMARTPA_MMI_SPK` 的 calibration 不同），不是 path。

**`speaker-protected` 也只是空别名。** `mixer_paths_qrd.xml:723`：

```xml
<path name="deep-buffer-playback speaker-protected">
    <path name="deep-buffer-playback" />      <!-- 只继承，无额外动作 -->
</path>
<path name="deep-buffer-playback">
    <ctl name="PRI_TDM_RX_0 Audio Mixer MultiMedia1" value="1" />
</path>
```

整个 1291 条 path 的 mixer 文件里，**没有一个带 "protect" 字样的控件**。

**唯一真实存在的保护是 ADSP 的 `SPEAKER_PROTECTED` 用例**，且只走专用设备名：

| SND_DEVICE | acdb_id |
|---|---|
| `OUT_SPEAKER_PROTECTED` | **124** |
| `OUT_VOICE_SPEAKER_PROTECTED` | 101 |
| `OUT_VOICE_SPEAKER_2_PROTECTED` | 150 |

普通音乐播放用的是 `OUT_SPEAKER` → **213**，不走 124。
启用 124 需要 ADSP 加载 `spk_protection` topology 并由 `libacdbloader` 通过 APR
在用户态下发 —— 主线内核没有这条通路，且这属于 Android HAL 层能力。

**外放结论：Android 实际做的 = 我们做的**（同一条 TDM 路由、同一套寄存器序列、
同样旁路 DSP）。外放（4ch/S16/48k、四喇叭分侧、11 dB、四麦）**可以判过**。

---

## 3. 纠正：slot 映射 `{0,1,0,1}` 是正确的

初版我担心"每侧两个喇叭分别放 L 和 R，声像会塌"。**这个推断错了**，错在把
amp0/amp1 当成"左侧两个"。

从厂商 XML 的场景命名与 `0x26` 默认值可以还原真实布局：

| 功放 | 默认 0x26 | 对应场景 | 物理位置 |
|---|---|---|---|
| amp0 (0x34) | `0030` → slot **0** | `AT_POWER_ON_PRI_L` | **左**·主排 |
| amp1 (0x35) | `1031` → slot **1** | `AT_POWER_ON_PRI_R` | **右**·主排 |
| amp2 (0x36) | `2032` → slot **2** | `AT_POWER_ON_SEC_L` | **左**·副排 |
| amp3 (0x37) | `3023` → slot **3** | `AT_POWER_ON_SEC_R` | **右**·副排 |

（`AT_POWER_ON_SEC_L/R` 在 amp2/amp3 的 XML 里都用 mask `0x00ff` 写 `0x0030`，
即单测时都听 slot0——进一步印证它们同属"副排"。）

所以真实分侧是 **奇偶不是前后**：左 = amp0 + amp2，右 = amp1 + amp3。

PipeWire 的 4 通道顺序是 `FL,FR,RL,RR` → TDM slot 0/1/2/3。
`{0,1,0,1}` 的实际效果：

- 左侧 amp0 听 slot0 = **FL**，amp2 听 slot0 = **FL** → 左侧两喇叭都放左声道 ✅
- 右侧 amp1 听 slot1 = **FR**，amp3 听 slot1 = **FR** → 右侧两喇叭都放右声道 ✅

**立体声完全正确。** 而我当时建议的 `{0,0,1,1}` 会让左侧 amp0=FL、amp2=FR
——那才是把 L/R 混到同一侧，会真的塌。**结论：不要动这个映射。**

至于原厂 `{0,1,2,3}`：那是给 4 通道内容（AT 多声道测试）准备的。日常播放是 2.0 内容，
上层 upmix 到 4ch 时 RL/RR 只是 FL/FR 的复制或 0，听 2/3 会让两个喇叭哑掉。
现在的做法是在 2.0 前提下唯一正确的选择，代价是真 4 通道内容时 RL/RR 被丢弃
（这块板也不会有真环绕内容，可接受）。

---

## 4. 剩下的三条是"通路"不是"音质"

| 通路 | 状态 | 判据 |
|---|---|---|
| DP / HDMI 音频 | dai-link 未启用 | 需要 USB-C→HDMI 线 + DP 出图先通 |
| USB-C 耳机 | 未测 | 插一副 USB-C 耳机，看 MBHC 是否上报 headset、能否出流 |
| 蓝牙 A2DP | 未测 | 已配对 `OPPO Enco Air4i` 等 8 个设备，`bluetoothctl connect` + 播 tone 即可 |

好消息是 q6routing 里 **`DISPLAY_PORT_RX Audio Mixer MultiMedia1..8` 与
`HDMI Mixer MultiMedia1..8` 控件都在**，补 dai-link 不需要改路由表。

---

## 5. 明确不值得改的（维持初版结论）

- **S16 → S24/S32**：`sm8250_be_hw_params_fixup()` 无条件
  `snd_mask_set_format(fmt, S16_LE)`（`sm8250.c:79`）。要改得同时动内核 fixup、
  TFA 的 TDM 配置、PipeWire 规则三处，而四颗小喇叭 THD+N 本来就在 −60 dB 量级，
  16 位的 96 dB 动态范围**不是瓶颈**。收益≈0，回归风险不低。
- **48 k → 96 k**：`PRI_TDM_IBIT = 6.144 MHz` 是按 48k×4ch×16bit 配的。
- **音效链**：华为 Histen/HRTF 在 `/odm/etc/hvs/` 是闭源二进制，无 Linux 加载器。

---

## 6. 结论与建议

**"外放最优吗？"** —— **是。** 链路：
`PipeWire 4ch/S16/48k → Q6 AFE PRIMARY_TDM_RX_0 → 四颗 TFA9874（厂商初始化序列 + 11 dB）`，
四通道、四喇叭、左右分侧全部正确。

关键是与 Android 逐项对比过（`harmony/acdb/` 下已存 6 个原厂文件）：

| 项 | Android 鸿蒙 | 我们 | 判定 |
|---|---|---|---|
| 路由 | `PRI_TDM_RX_0 Audio Mixer MultiMedia1=1` | 同 | 一致 |
| 功放寄存器 | `INIT_CHIP` + `MMI_POWER_ON_SPK_ALL` | 逐字节同 | 一致 |
| 功放 DSP | `0x00 bit3+bit4` 复位旁路 | 同 | 一致 |
| 音量 | ADSP 查 `AVOLLUT`（acdb 213） | 软件算 | 等价 |
| 保护 | 无（DSP 旁路） | 无 | 一致 |

没有可榨的余量了。

**"整体音频最优吗？"** —— 不是，但缺的**只是三条通路**，不是音质、也不是保护：

1. DP / HDMI 音频（dai-link 未启用，需先有 DP 出图）
2. USB-C 耳机（未插线实测）
3. 蓝牙 A2DP（已配对设备未开机）

**建议顺序**：① 蓝牙 A2DP（耳机出盒就能测）→ ② USB-C 耳机（插线）
→ ③ DP 音频（等出图）。

"ACDB 213 灌进功放"这一项**从 TODO 里删掉** —— 见 §2，它既不存在于功放，
也不需要存在于功放。若确实想加数字侧兜底，`PipeWire builtin.limiter`
比追 ADSP topology 便宜两个数量级。
