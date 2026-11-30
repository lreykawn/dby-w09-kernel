# 充电分档（#22）：我们和鸿蒙差在哪一档

日期：2026-11-24 02:0x
设备：DBY-W09，`7.2.10-dby-w09`，电量 79%，电池 4.10 V / 26.1 ℃

---

## 0. 一句话结论

**5 V 这一档已经对齐（我们 1.5 A，鸿蒙 1.4 A），差的是「升压档」：FCP 9 V 和 SCP 10 V
一次都没协商过，所以永远停在 5 V。** 而 SCP 那条路在本机大概率没有硬件——不是没写驱动。

---

## 1. 现状实测（不是推测）

```
$ cat /sys/class/power_supply/dby-chg/{online,status}
1 / Charging
$ cat /sys/class/power_supply/dby-fg/{voltage_now,current_now,capacity,temp}
4095448 / -29785 / 79 / 261
$ cat /sys/class/power_supply/tcpm-source-psy-*/{voltage_now,current_max,usb_type}
5000000 / 0 / [C] PD PD_PPS PD_SPR_AVS PD_PPS_SPR_AVS
$ cat /sys/class/typec/port0/{power_role,data_role,preferred_role,power_operation_mode}
[sink] / device / sink / default
$ cat /sys/class/typec/port0-partner/{supports_usb_power_delivery,usb_power_delivery_revision,type}
no / 0.0 / not_dfp
```

`dby-chg/status`（debugfs）：

```
compute: icl_reg=1e  contract_mv=5000  contract_ma=0  icl_writes=0
         allow_reg=00  enable_reg=01  full=0  feeding=1
         voltage_uv=4102284  current_ua=45898  temp_decic=261  capacity=79
```

三件事从这组数里读出来：

| 观察 | 含义 |
|:--|:--|
| `icl_reg=1e` = 30 × 50 mA = **1.5 A** | 输入限流已经设到位，不是「被限在 500 mA 而没改」 |
| 实际进电池只有 46 mA | 不是我们限的，是**源给不出来**：5 V × 0.5 A = 2.5 W，屏亮待机就吃掉 2.3 W |
| `partner` 的 `data_role=host`、`supports_usb_power_delivery=no` | 这是**插在电脑 USB 口上**（SDP，500 mA，非 PD），不是充电器 |

⇒ 「现在充得慢」这条现象**不能用来评价充电实现**。要评价必须换源。

### 1.1 换成大功率充电器之后（2026-11-24 02:1x，用户换上实体大功率头）

```
partner: supports_usb_power_delivery=no  usb_power_delivery_revision=0.0  type=not_dfp
source-psy: voltage_now=5000000  current_max=0
dby-chg:   icl_reg=1e(1.5 A)  contract_mv=5000  contract_ma=0  icl_writes=0
dby-fg:    voltage_now=4207508  current_now=1000487(≈1.0 A 进电池)  capacity=79  temp=24.9C
```

| 观察 | 含义 |
|:--|:--|
| VBUS 仍是 **5 V**，`contract_ma=0` | **一次升压都没谈成**。这不是「没写代码」，是「对端没有 PD 广播，或对端是华为 SCP（不走 PD）」 |
| 进电池 **1.0 A**（≈4.2 W），输入侧 ≈1.4 A × 5 V | 5 V 档已经吃满：`icl_reg=1e` = 1.5 A，硬件自动选的，比鸿蒙 AC 档的 1.4 A 还高一点 |
| `data_role` 从 host 变成 device | 上一轮插的是电脑（SDP 500 mA），这一轮才是真充电器 |

**判据要点**：华为 40 W 头（SCP/FCP）**不广播 PD**，所以「partner 说 no PD」不能反证我们
的 PD 栈坏了。要验 PD 必须用**真正的 PD 源**（笔记本的 USB-C 充电器最方便）。
这一条决定 §5 的 A 路线成不成立，是目前唯一没有答案的问题。


---

## 2. 我们现在的分档逻辑（`drivers/power/supply/dby-chg.c`）

| 参数 | 值 | 出处 |
|:--|:--|:--|
| ICL 寄存器 | `0x1370`，LSB **50 mA**，范围 `0x0a`–`0x28` | `dby-chg-core.h:110-116` |
| 5 V 时 ICL | `0x1e` = **1.5 A** | `DBY_CHG_ICL_DEFAULT` |
| ≥ 8.5 V 时 ICL | `DBY_CHG_ICL_9V_MAX_UA` 3 A（夹到 `0x28` = 2 A） | `dby_chg_icl_target()` |
| 9 V 额外放行 | `ALLOW_REG 0x1344` 写 `DBY_CHG_ALLOW_9V` | `dby_chg_allow_target()` |
| 温度窗 | **12–42 ℃**，窗外出界直接停充 | `DBY_CHG_TEMP_MIN/MAX` |
| 满充判据 | 4.38 V 且 < 200 mA 连续 180 s | `DBY_CHG_FULL_UV/TERM_UA` |
| 充电上限 | 模块参数 `limit_pct`（50–100），3 % 迟滞 | 见 PARITY §7.3 |
| 暴露给用户态 | 只有 `ONLINE` / `STATUS` 两个只读属性 | `dby_chg_props` |

**注意**：`0x1344`/`0x1366` 这两个「allowance / option」寄存器已经在写，
说明当初是给「将来会来 9 V」留的位置——但**没有任何代码去要求 9 V**。
换句话说：升压档的**下游**（电流、放行）都在，**上游**（谁去谈电压）不存在。

---

## 3. 鸿蒙的分档表（`hw_product/etc/xml/chargemonitor_config.xml`，板上代号 `MARX`）

```xml
<watchpoint name="in_charge_cc_limit">
  <argument_FCP>2000</argument_FCP>   <!-- 9 V 快充：2.0 A -->
  <argument_AC>1400</argument_AC>     <!-- 5 V 普通充电器：1.4 A -->
  <argument_SCP>3000</argument_SCP>   <!-- 华为超级快充：3.0 A -->
```

| 档 | 电压 | 电流 | 功率 | 我们 |
|:--|:--|--:|--:|:--|
| AC（DCP） | 5 V | 1.4 A | 7 W | ✅ 1.5 A（略高，安全） |
| FCP | 9 V | 2.0 A | 18 W | ❌ 从不协商 |
| SCP | 10 V | 3.0 A | 30 W（标称 40 W 靠直充+电荷泵） | ❌ 无硬件证据 |
| 直充 | — | — | `support_direct_charge=100` | ❌ 没有电荷泵 |

其余配置项（供对照，不逐条实现）：

- 温度分段 `-10 / 0 / 10 / 45 / 50 ℃`；`temperature_abnormal` 只在 `<10 或 >45` 报警，
  即**鸿蒙的可用窗口比我们宽**（我们 12–42 就硬停）。
- `IBus_class` 1.2 A / 2.0 A / 3.0 A 三张采样阶梯（0/500/1000/1500/2000/3000 mA），
  是**监控采样点**，不是限流曲线。
- `iin/ichrg_current_limit_monitor` 同样只是采样阶梯。
- `system_big_consumer`（1400 mA / 10 ℃ / 45 / 80）、`no_ibus`（50）、`ibus_lower`（700）
  是异常上报阈值。这些属于「充电大数据」，我们不需要。

---

## 4. 为什么 SCP 大概率做不到（三条独立证据）

1. **没有电荷泵 IC。** Linux 侧 i2c 全表：`11-0031 rt8555`、`15-001c nb7vpq904m`、
   `15-0043 fsa4480`、`20-000c dw9714`、`20-0036 ov13b10`、`22-0021 hi846`、`3-002b mt5727`。
   一个充电 IC 都没有；11-23 扫过的 `0x50–0x5f` 也全空。SCP 的 10 V/4 A 必须过电荷泵
   （2:1 分压），没有 IC 就是没有。
2. **厂商模块目录只剩 15 个文件**（`gspca_main/lcd/llcc_perfmon/...`），看不到任何
   charger / pump 模块——这个镜像把充电驱动编在内核里，而我们的厂商内核树只解出了
   `crypto/` 和 `scsi/`（71 MB），**拿不到源码**。
3. **`support_direct_charge=100`** 说明原厂走的就是直充+电荷泵架构，
   和「单 PM8150B 直充」不是同一套电源拓扑。

**结论：SCP（40 W）不作为目标。** 目标只能定在 FCP 9 V / 18 W，或者 PD。

---

## 5. 三条可行路线，按性价比排

| 路线 | 靠什么 | 需要 | 风险 |
|:--|:--|:--|:--|
| **A. PD sink**（推荐先试） | 主线 TCPM 已有 sink PDO 选择逻辑，`tcpm-source-psy` 就是协商结果 | 一个 PD 充电器（现在插的是电脑，`supports_usb_power_delivery=no`） | 低：全在主线代码里；要先确认 DTS 的 sink PDO 表 |
| **B. FCP 9 V** | SMB5 的 HVDCP 状态机（D+/D- 握手，与 QC2.0 class A 同协议） | SMB5 寄存器位定义。**厂商源码没有、datasheet 不公开** | 中高：盲写充电寄存器可能烧口/烧线 |
| **C. SCP 10 V/4 A** | 电荷泵 + 华为私有协议 | 硬件不存在 | 不做 |

A 的具体待办：读 `board.dts` 的 `typec`/`tcpm` 节点确认 `sink-pdos` 是否只有 5 V；
有 PD 源之后 `tcpm-source-psy` 的 `voltage_now` 应变成 9000000、`current_max` 变成
1500000–3000000。**这一步不改内核也能验**（换源即可观测），是最便宜的判据。

---

## 6. 待测清单（需要物理动作，按顺序）

1. **插原装 40 W 充电器**，看 `tcpm-source-psy` 的 `voltage_now`：
   若仍 5 V ⇒ 我们确实一次都没协商（预期）；若 9 V ⇒ FCP 是硬件自动的，只需调 ICL。
2. 插**任意 PD 充电器**（笔记本的 USB-C 充电器即可），看 `partner/supports_usb_power_delivery`
   与 `voltage_now`。这一条决定 A 路线是否成立。
3. 上述任一源下 `cat /sys/kernel/debug/dby-chg/status`，记录 `icl_reg` 与 `contract_ma`，
   确认 ICL 会跟着电压档变（≥8.5 V 走 3 A 分支）。

---

## 7. 已落地：温度窗对齐 + 高温降流（`6e7f5ae`）

**改了什么**（`drivers/power/supply/dby-chg-core.h` + `dby-chg.c`，只碰判定，不碰任何寄存器写路径）：

| 项 | 改前 | 改后 | 依据 |
|:--|:--|:--|:--|
| 充电温度窗 | 12–42 ℃ | **10–45 ℃** | 鸿蒙 `temperature_abnormal` = `<10 或 >45` |
| 42–45 ℃ 行为 | **整段停充** | 输入限流夹到 **1.0 A**（`0x14`），继续充 | 鸿蒙是降流不是断电 |
| 可观测性 | 只有 `reason_mask` | `dby-chg/status` 新增 `temp_band= / derate_at= / window= / derated_icl_reg=` | 不用再靠电流反推 |

**刻意保持惰性**：夹子在 `target==0`（5 V 非 PD 源、驱动故意不接管 ICL）时不写寄存器。
零 target 的语义是「别动」，不能因为天热就变成一次写。

**怎么验**（需要重启后）：
- `cat /sys/kernel/debug/dby-chg/status | grep temp_band` → 26 ℃ 时应为 `temp_band=normal window=100..450`。
- 想真验降流段，把电池加热到 40 ℃ 以上：`stress-ng --cpu 8` 跑十几分钟，看
  `temp_band=derated` 之后 `icl_reg` 是否落到 `14`。**注意这只有 PD 源才看得到**，
  5 V 源下 ICL 归固件管。

**实测（2026-11-24 01:42 重启后，内核 `#101` 构建于 01:38:18）**：

```
$ uname -v   → #101 SMP PREEMPT Tue Nov 24 01:38:18 CST 2026
$ dby-chg/status
reason_mask=0x0 feeding=1 full=0
icl_reg=1e src=C contract_mv=5000 contract_ma=0 icl_writes=0
temp_band=normal derate_at=400 window=100..450 derated_icl_reg=14
$ dby-chg/status=Charging  capacity=80
```

开机自检 64 项正常 / 2 项警告 / 0 失败，充电正常。**新判定已生效**（`temp_band` 字段只有新代码才有）。


