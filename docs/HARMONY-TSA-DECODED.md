# HarmonyOS 触摸栈参数与算法解码

> 2026-11-23。对象：`libtsa_v1.so`(1.1M) / `libtsaprmt_v1.so`(56K) / `aptouch_daemon`，
> 全部取自 super 分区 hw_product（erofs 未加密）。
> 目的：不再靠真机反复采数据拟合，直接取厂商的权威参数与公式。

## 1. 为什么能解

三个库都是 `stripped`，但 **`.dynsym` 里 493 个 `TSA_*` 导出函数名完好**，
函数名本身就是算法目录：

| 类别 | 代表符号 |
|---|---|
| 几何参数 | `TSA_GetDim1Pitch` `TSA_GetDim2Pitch` `TSA_GetDim1Res` `TSA_GetDim2Res` `TSA_GetXRes` `TSA_GetYRes` `TSA_SetResScale` |
| 边缘 | `TSA_SideToEdge` `TSA_DimEdgeToSide` `TSA_GetDimEdge` `TSA_RptTouchXEdgeWidth` `TSA_RptTouchYEdgeWidth` |
| 坐标 | `TSA_RptTouchXPos` `TSA_RptTouchYPos` `TSA_CoreTouchDim1Center` `TSA_CoreTouchDim2Center` |
| 尺度 | `TSA_RptTouchSizeInMM` `TSA_RptSQDistDisplayPixelFromPrevPos` `TSA_RptSQDistMMFromPrevPos` |
| 笔 | `TSA_RptASAXPos` `TSA_RptASAYPos` `TSA_InStylusHPP3Mode` `TSA_SetASABluetoothPressure` |

这些都是 **16~180 字节的小 getter**，反汇编即可直接读出结构体偏移和常量，
不需要 Ghidra，`aarch64-linux-gnu-objdump --start-address` 足够。

## 2. 运行时上下文结构体（ctx）

`ctx = *(GOT + 2216)`（`adrp x0, ec000; ldr x0, [x0, #2216]`）

| 偏移 | 类型 | 语义 | 出处 |
|---|---|---|---|
| +20 | u8 | DIM1 轴向标志 | `TSA_GetXRes` 里与 +21 比较 |
| +21 | u8 | DIM2 轴向标志 | 同上；两者不等时 X 取 DIM2 |
| +22 | u8 | 轴交换标志 | `TSA_SideToDimEdge` 分支 |
| +23 | u8 | **DIM1 电极间距** | `TSA_GetDim1Pitch` |
| +24 | u8 | **DIM2 电极间距** | `TSA_GetDim2Pitch` |
| +25/+26 | u8 | **节点数 32/50** | 参数块实测 |
| +132 | u16 | ResScale | `TSA_SetResScale` |
| +138 | u16 | **DIM1 分辨率** | `TSA_GetDim1Res` |
| +140 | u16 | **DIM2 分辨率** | `TSA_GetDim2Res` |

另一个 ctx（触摸对象表）`*(GOT+2152)`，+32/+34 为 u16 的 DIM1/DIM2 长度。

## 3. 参数库结构与定位方法

`libtsaprmt_v1.so` 里是 **4 个参数块，stride = 4840 字节（0x12E8）**，
前 22 字节是项目名 ASCII，之后直接是 ctx 字段。

定位手法（可复用）：

1. `.rodata` 里找 u16 1600 / 2560 成对出现，间距正好 0x12E8 → 得到 stride。
2. `.data` 的指针表在 `0x1d770`，但文件内容是 0 —— **是 `R_AARCH64_RELATIVE` 重定位**。
   `readelf -rW` 取 addend 才拿到真实地址：
   `0x2d40 / 0x4028 / 0x5310 / 0x65f8`，间距 0x12E8，完全吻合。
3. `TSAFlashPrmt_LoadProject` 反汇编给出三个 memcpy 尺寸
   **4836 / 4908 / 5584** —— 三类参数结构体的真实大小。

## 4. 四个项目块（结构完全一致）

| 项目名 | 块地址 | +23 | +24 | +25 | +26 | +138 | +140 |
|---|---|---|---|---|---|---|---|
| W259AX1100 | 0x2d40 | 73 | 75 | 32 | 50 | 1600 | 2560 |
| W2599Z1300 | 0x4028 | 73 | 75 | 32 | 50 | 1600 | 2560 |
| W2599Z2700 | 0x5310 | 73 | 75 | 32 | 50 | 1600 | 2560 |
| W2599Z1100 | 0x65f8 | 73 | 75 | 32 | 50 | 1600 | 2560 |

**单位判定（关键）**：间距 73/75，若单位 1/16 mm →

- Y：32 × 4.5625 = **146.0 mm**，1600 px ⇒ 10.96 px/mm
- X：50 × 4.6875 = **234.4 mm**，2560 px ⇒ 10.92 px/mm
- 两轴 px/mm 一致（差 0.4%），对角线 √(234.4² + 146²) = **276.2 mm = 10.87 in**

MatePad 11 标称 10.95 英寸。四个数字自洽 ⇒ 参数为真、单位为 1/16 mm。

## 5. 由此确定的物理布局（此前的推算方向相反）

```
长边 50 个电极  ←→  X 轴 2560 px   （驱动里是 NVT_ROWS）
短边 32 个电极  ←→  Y 轴 1600 px   （驱动里是 NVT_COLS）
```

笔帧同样印证：`NVT_PEN_X_LINES = 32`（短边），
两条 Y 线槽 `NVT_PEN_Y_BASE0/1` 各 50 采样（长边）。

## 6. 坐标公式

`libtsa` 的换算是纯线性，电极中心在半个节距处：

```
px = (node + 0.5) × Res ÷ N

X: px_x = (node_x + 0.5) × 2560 / 50 = 51.2·node + 25.6
Y: px_y = (node_y + 0.5) × 1600 / 32 = 50.0·node + 25.0
```

此前用 HarmonyOS 真值拟合出的 `px = 49.98·node + 25.74`，
与 **Y 轴**公式（50.0·node + 25.0）吻合，误差 0.05%/0.7 px
⇒ 反证：那条拟合曲线是 Y 方向（32 电极）的，不是 X。

## 7. 已确认的驱动 bug（2026-11-23 修）

1. **XY 交换（致命）**：手指 `x = f(col)`，col 只有 32 个节点，
   x 最多到 1600 px ⇒ 屏幕右侧 37% 映射不过去；
   y 用 50 节点算出 2613 再被 clamp 到 1600 ⇒ 下半屏全挤底边。
2. **笔同样交换**：xq 来自 32 条 X 线（短边 = Y），却当 X 用。
3. **分母用 N-1**：把节点 0..N-1 摊到 0..max，认定首电极在屏幕边缘，
   中央勉强、越靠边越外扩 ⇒ 两端各差约 25 px。
4. **缺半节点偏移**：电极中心在半个节距处。
5. **两套公式**：笔走拟合仿射、手指走等分，必然系统性错位。

修法：统一为 `nvt_axis_px(q16, max, nodes)`，
笔、手指共用；`use_calib` 新增模块参数默认 0（旧 DT 校准表基于错误轴序，已失效）。

## 8. 尚未解决的

- 边缘/角落增益补偿。`libtsa` 里有 `TSA_RptTouchXEdgeWidth`（u8，clamp 到 15）
  记录触摸点离边的距离，供后续补偿使用；对应华为的 `edge compensatory` /
  `SignalDisparity_CompensationByScale`。真正做补偿的函数在大函数体内，
  尚未定位（需全函数体搜索 +432/+433 的读者）。
- 掌拒：`palm_area` 与 libtsa 的 palm 判据尚未对齐。
- 压力曲线：`TSA_RptTouchPressure` / `TSA_SetASABluetoothPressure` 未解。

## 9. 笔尖接触判定（tip down/up）—— 2026-11-23 解出

### 9.1 鸿蒙的笔是蓝牙链路，不是面板 digitizer

`TSA_StylusAftProcess`（0xb69f8，428 B）开头就是：

```
if (TSA_ASAAFEStatus() & 0x10) {           // ASA 通路在工作
    if (TSA_RptASAPressure() != 0)         // 蓝牙压力非 0
        → 用 TSA_RptASAXPos/YPos/Tilt 当坐标（并乘 Dim1/Dim2Res 换算像素）
}
→ 否则走面板帧路径
```

即：**只要蓝牙压力非 0，鸿蒙就用蓝牙的坐标和压力；面板只做辅助**。
ASA = Active Stylus Accessory，整套 API 齐全：
`RptASAInRange` / `RptASAPressure` / `RptASAButtonNum|Key|Status` / `RptASAInk`
/ `SetASABluetoothPressure` / `SetASABTPenHWVersion`。

### 9.2 tip down 的判据：压力迟滞 500 / 299

`TSA_SetASABluetoothPressure(p0,p1,p2,p3)`（0x74b84）把 4 个 u16 依次写进
`u16[4]`，然后调 0x62b64，后者的完整逻辑只有 20 条指令：

```
state = 0
if (state == 0 && pressure[3] >  0x1f4 /* 500 */) state = 1;
if (state == 1 && pressure[3] <= 0x12b /* 299 */) state = 0;
```

同时 `SetASABluetoothPressure` 末尾：

```
if (RptASAInRange() == 0)            → 清 tip 位
else if (pressure[3] == 0)           → 清 tip 位
else                                 → 置 tip 位
```

⇒ **鸿蒙的笔尖按下 = in-range && pressure[3] != 0，且用 500/299 迟滞
（300~500 之间保持原状态）。不看面板振幅、不看阈值 8 这种小门限。**

### 9.3 蓝牙报文的压力有 4 个采样，取最后一个

实测 hidraw 报文（**17 字节**，dd bs=17 后按 `55 c2 8b` 定位包首）：

```
55 c2 8b | 14 05 14 05 4d 05 4d 05 | 00 01 62 00 | d9 44
  ^       p0    p1    p2    p3      b11..b14    尾+序号
           1300  1300  1357  1357
```

- `p0..p3` 在偏移 **3/5/7/9**，小端 u16。
- 鸿蒙只读 `[3]`（最新那个）判按下。
- 我们的实现原来读偏移 **3**（最旧的），天然比鸿蒙晚 3 个采样。

### 9.4 落地改动（`dist/pen/matepad-pen.py`）

| 项 | 原来 | 现在 |
|---|---|---|
| 压力采样 | 偏移 3（最旧） | **偏移 9（最新），无符号** |
| 接触判据 | 面板 `amp0 >= 800` | **压力迟滞 `>=250` down / `<=120` up** |
| amp 用途 | 唯一判据 | 仅 `--amp-fallback` 兜底（默认关） |
| 无报文超时 | 150 ms | **400 ms** |

轻点丢失的直接原因：轻点时 `amp0` 实测 700~900，正好跨在 800 门限上；
而压力能把它单独挑出来。面板振幅只能区分「远离 / 贴近 / 压上」，分不出
「轻点」与「贴近 1 mm 悬停」——鸿蒙压根不用它做这件事。

### 9.5 门限不能照抄 500：实测本机笔的压力整体偏低

**注意 9.2 的 500/299 是华为那支笔的标定值，照搬过来会丢四分之一的点击。**

2026-11-23 用 `/dev/shm/pen-trace` 的 5328 个真实报文（78 秒活跃）统计：

| 量 | 值 |
|---|---|
| 非零压力 p5 / p25 / p50 / p75 / p95 | 333 / **497** / 664 / 1005 / 2049 |
| 非零但 < 500 的样本 | **25.3%** |
| amp0 < 600 时的压力非零率 | **0%**（1720 个样本） |

`p25 = 497` 几乎正好落在 500 上，所以四分之一真实接触被判成「没碰到」——
这是「轻点丢、点击不灵」的直接来源，与算法结构无关，纯属标定值不匹配。

反过来，amp0 < 600 时压力恒为 0，说明零值区间分得非常干净，门限可以
大方地往下放而不会引入幽灵接触。最终取 **250 / 120**。

| amp0 区间 | 样本 | 压力非零 | 非零中位 |
|---|---|---|---|
| 0–600 | 1720 | 0% | — |
| 600–1000 | 134 | 11% | 614 |
| 1000–1500 | 173 | 66% | 572 |
| 1500+ | 3301 | 97–99% | 633–705 |

**压力残值在 amp 上不可见**（2026-11-23 复核，412 包 / 4 段接触）：

抬笔瞬间 BLE 压力会滞后 1~2 包才归零，这两包的压力是 146 / 106，
但 amp0 已经是 **68**（与完全悬停时逐字节相同）。真实接触的 amp0
最低也有 1083、p5 = 1504。

| 类别 | n | amp0 范围 | 压力范围 |
|---|---|---|---|
| 压力非零的残值 | 2 | **68** | 106–146 |
| 真实接触 | 110 | **1083–2825** | 311–1445 |
| 完全悬停 | 297 | 68（p95 = 651） | 0 |

两组之间隔 15 倍且零重叠。所以 amp 不是「压力的替代」，而是压力的
**正交校验**：它能在压力为 0 时提前给出接触（136 Hz 面板节拍），也能在
压力为残值时否定伪接触。250 门限恰好挡住了这次残值（146 < 250），
但那是运气——结构上该用 amp 兜住。

**但「取或」不能配 800 门限。** 9.5 的表已经写明了原因：

| amp0 区间 | 压力非零率 | 若按该区间判接触 |
|---|---|---|
| 0–600 | 0% | 全错 |
| 600–1000 | **11%** | 89% 是幽灵接触 |
| 1000–1500 | 66% | 34% 是幽灵接触 |
| 1500+ | 97–99% | 可用 |

`--amp-fallback` 当年被否决（「轻点会丢」）用的是 800 门限——轻点的 amp0
正好落在 600–1000 这段 11% 的夹缝里，既测不准接触又测不准悬停。
**真正可用的只有 ≥1500 这一档**（97~99% 可靠），它的代价是轻点拿不到
提前量，但那本来也该交给压力判据。

所以正确形态是：

```
touch = tip_down or (amp0 >= 1500 连续 contact_hold 帧)
```

- 正常落笔：amp 立刻 ≥1500 → 出墨不等 BLE
- 极轻点（amp 700~900）：amp 不触发，等 BLE 压力 ≥250（实测轻点最低 311）
- 抬笔：压力归零只要 1 包（15 ms），amp 掉档要 8 帧（64 ms）→ 压力先赢
- 幽灵接触：门限 1500 落在 97~99% 的干净区，不会误报

> 未落地。改这个会动笔的手感，得先确认用户现在到底哪里不满意，
> 否则等于在健康的数据上乱调。

### 9.6 报文率是 68 Hz，不是 5.4 Hz（此前判断有误）

同一批 trace：包间隔中位 **14.8 ms**（p90 = 28.8 ms），78 秒 5328 包 ≈ **68 Hz**。
报文成簇到达（簇内 <5 ms，簇间 25~30 ms），偶发 200~270 ms 空档（78 秒里 10 次）。

早前把「压力非零的连续簇数 / 总时长」当成报文率，算出 5.4 Hz / 185 ms，
据此认为点击延迟的根源在 BLE——**这个结论是错的**。真实延迟只有约 15 ms，
点击不灵的根因是门限，不是带宽。4 个采样也不像 4 个时间点（实测成对重复：
`1300 1300 / 1357 1357`），更像 2 路传感器各冗余一次。

## 10. 压力链与边缘兜底（2026-11-23 第二部分）

### 10.1 字符串把整条链路写出来了

`strings libtsa_v1.so` 里有一组自解释的日志格式串，位置 0xd3891 起：

| 字符串 | 含义 |
|---|---|
| ` EDGE SIGNAL TOO LOW, BL PRESS NOT ZERO!!!` | 边缘信号太低、蓝牙压力非零 —— 此时相信压力，不用面板信号断笔 |
| ` SIGNAL TOO LOW, BL PRESS NOT ZERO!!!` | 同上，非边缘版本 |
| `DBY signal = %d, enterSuppressThold = %d.exitSuppressThold = %d` | 信号抑制的**双门限**（进入/退出） |
| `Using Note-Scenario PressCurve!` / `Using Paint-Scenario PressCurve!` | 两套场景压力曲线 |
| `PressCurve Pre_Press:%d, Mapped_Press:%d, Multiplied_Press:%d` | 压力变换三段：曲线映射 → 乘系数 |
| `PRESS: cnt,%d,using,%d,iir,%d,%d,press,%d,%d,%d,%d` | 压力还有 **IIR** 滤波 |
| `../../src/Extension/ASA/Alg/no_press_ink/asa_no_press_ink.c` | 无压力也出墨的算法（轻触起笔） |
| `maxClickSuppressDistance` / `clickSuppressDistance` | 点击抑制距离，**下发给固件**（`TSA_ScenarioProcess` 里 `DaSetFeature`），不是软件算的 |

结论：鸿蒙的笔触链是
**原始压力 → PressCurve 映射 → ×系数 → IIR → 上报**，
并且在面板信号弱（边缘）时用蓝牙压力兜底。

### 10.2 压力曲线表的位置

`libtsa_v1.so` `.rodata` 里唯一的 255 项单调 u16 表在 **0xd1514**：

```
i=0    1    2    3    4    8   16   32   64  128  192  254
v=177  281  354  412  458  589  739  924 1072 1246 1348 1418
```

前段陡、后段平，接近 `v ≈ 177 + 224·ln(i)`（i=1 与 i=254 两端精确吻合，
中段差 1~8%）。这是「轻压就给明显粗细、重压趋饱和」的手感曲线。
索引不是原始压力（原始压力可到 1700），应是归一化到 0..254 后的值。

**尚未启用**：index 的归一化方式没确认，直接套会把笔迹压得过粗，
所以先只记录，不动实现。

### 10.3 已经落地的两处

1. **边缘兜底**（`matepad-pen.py` `handle_panel`）：面板发 `BTN_TOOL_PEN=0`
   时，若蓝牙压力仍 > `tip_release`，不再收笔、不再 `_drop_touch()`，保持工具和
   坐标。这是鸿蒙 `EDGE SIGNAL TOO LOW, BL PRESS NOT ZERO` 的直接翻译。
   之前这里无条件收笔，边缘写字时会切一刀，表现为「偶发卡顿」。
2. **报文读取限流**：`read_pressure()` 一轮最多读 16 包。原来一直读到
   `BlockingIOError`，笔连接抖动时内核会堆一批报文，主循环被按在那里
   几十毫秒，那段时间坐标不更新，就是一次可见的停顿。

## 11. 这支笔的 HID 描述符：没有 digitizer，没有 tip switch

`/sys/class/hidraw/hidraw0/device/report_descriptor` 可静态读取（4096 字节，
实际内容到 `0xc0` 结束）。解析结果只有三个顶层 Collection：

| Report ID | Usage Page | 内容 |
|---|---|---|
| `0x01` | Generic Desktop / Mouse | 3 个按钮位 + 5 位填充 + **相对** X/Y（±127）+ 滚轮 |
| `0x02` | Keyboard | 8 位修饰键 + 6 个键（0x4b–0x70） |
| `0x55` | Vendor 0xFF00 | 2 字节 + **4 × i16** + 6 字节 |
| `0x57` | Vendor 0xFF00 | 4 字节 |
| `0x58` | Vendor 0xFF00 | 8 字节 |

**结论（架构级，决定了不可能有更快的接触信号）：**

- **没有 Usage Page `0x0D`（Digitizer）集合**，所以既没有 `Tip Switch`
  位，也没有 `In Range` 位，更没有绝对坐标。
- 因此「笔尖是否碰到玻璃」在这条链路上**只能从压力推断**，不存在硬件
  上报的布尔量。凡是「读一个 tip 位就完事」的方案在这支笔上不成立。
- `Report ID 1` 是相对鼠标，不能用于绝对定位；它对应桌面上那个
  `M-Pencil Mouse` 设备，属于干扰源，不要拿它当坐标输入。

`0x55` 的 `4 × i16` 就是 `9.3` 里的压力采样。剩下 `0x57`（4B）/`0x58`（8B）
在整个 78 秒活跃期里没出现过——`pen-trace` 与 `dd /dev/hidraw0` 都只见到
`0x55`，推测是按键/倾斜/电量一类的按需上报，不影响笔迹。

## 12. 手触定位：鸿蒙走 TPP，峰位与边缘补偿都在固件里（2026-11-23 22:3x）

这一节要回答的是「手触定位为什么做不到鸿蒙那么准」。结论是架构性的，
决定了**继续翻 `libtsa` 不会有收获**，别再在这里耗时间。

### 12.1 本机启用的是固件算峰，不是 libthp 主机算法

`libs/thp_project_id_match_rules.xml` 里四个同板项目（`W2599Z1100/1300/2700`、
`W259AX1100`）的 `feature` 全部是 **`0x78`**：

| bit | 值 | 含义 | 本机 |
|---|---|---|---|
| 3 | 0x08 | `EFEATURE_BLUETOOTHPEN` 蓝牙笔 | ✅ |
| 4 | 0x10 | `EFEATURE_UPDATEFW` 长时固件升级 | ✅ |
| 5 | 0x20 | `EFEATURE_FP_AUXILIARY` 指纹防伪 | ✅ |
| 6 | 0x40 | `EFEATURE_MULTI_FREQ_NOISE` 多频点抗噪 | ✅ |
| **10** | **0x400** | **`EFEATURE_DAE_V3` 默认启动 thp_v3** | ❌ **未置位** |
| 0 | 0x01 | `EFEATURE_AFT` 防误触 | ❌ 未置位 |

`0x78 = 0x08|0x10|0x20|0x40`，**bit10 为 0**。所以：

- 走的是 **TPP（TP processor，固件内部算峰）**，不是 `thp_v3` 主机算法。
  `libthp.so` / `libthp_v3.so` 各只导出 `thp_main` / `ThpMain` 一个入口，
  是完整算法 blob，但**本机根本不加载它做坐标**。
- 也**没有 AFT 防误触**，所以我们不需要复刻防误触那一套。

### 12.2 坐标是固件给的 Q8.8 峰位，host 只做线性换算

`TSA_RptTouchXPos(id)` 不是简单的 getter，它有个前置判断：

```asm
ldr  w1, [ctx, #252]      ; flags
tbz  w1, #18, 0x350e4     ; bit18=0 → 走完整的换算函数
...  否则直接 ldrh w0, [obj, #8]
```

而 `0x350e4` 里的关键几步（`ctx+132` = ResScale，`ctx+150` = 每节点像素）：

```asm
ldrh w22, [obj, #378]     ; 峰位，Q8.8 定点
and  w2,  w2, #0xffff     ; 低字节 = 小数
asr  w19, w1, #8          ; 高字节 = 节点索引
scvtf s0, (float)(ctx[+150]) * (float)ResScale
fmul  s0, s0, (float)node
fmul  s2, s0, const * (float)frac
fadd  w0, (int)(s0 + s2)
```

要点：

- **峰位是 Q8.8**：1/256 节点 ≈ **0.2 px**（Y 50 px/节点、X 51.2 px/节点）。
  精度不是瓶颈，瓶颈是峰位本身准不准。
- 换算仍是线性的 `node × px_per_node`，与 §6 一致，**没有查表补偿**。
- 另一条分支 `TSA_IsIncellLcdSensorMappingFeatureEnabled()` 为真时也还是
  同一个线性式，只是系数来源不同。

### 12.3 所以边缘补偿必然在固件里，翻 so 是白费

`TSA_RptTouchXEdgeWidth` / `YEdgeWidth` 读的是 `obj+432/+433`（u8，clamp 到 15），
只是个**「离边距离」的记录值**。顺着 +432/+433 的读写点全查了一遍：

| 地址 | 性质 |
|---|---|
| `0x38bac` 一带 | 纯结构体拷贝（`src+428..437` → `dst+432..441`，偏移 +4） |
| `0x38bc8` 一带 | 同上，反向拷贝 |
| `0x3dd10` 一带 | **多帧融合**：`csel ..., cs` 取较大值、`orr` 合并位图、按 finger id 归并 |
| `0x45d00` / `0xb3188` | 清零/初始化 |

**没有任何一处把 edge width 拿去做坐标修正。** 原因很清楚：峰位是固件算的，
固件在算峰时就已经把边缘那部分残缺信号处理掉了，host 拿到的已经是修正过的
Q8.8。补偿不可能出现在 host 侧。

> 结论：**「从 libtsa 里挖出边缘补偿公式」这个方向不成立，到此为止。**
> 要改进边缘定位，只能改我们自己的解算，或者反汇编 TP 固件（性价比极低）。

### 12.4 我们的实际差距

| 环节 | 鸿蒙 | 我们 |
|---|---|---|
| 峰位来源 | 固件 TPP，Q8.8 | **host 连通域差值加权质心，Q4** |
| 边缘补偿 | 固件内（含） | **无** |
| 换算 | `node × px_per_node`，线性 | 同一个线性式（已复刻，§6） |

实测差距（`gt-analyze.py`，1050 帧真机触点）：

- 角落 5×5 能量 **7389**，中央 **18500** —— 只剩 **40%**
- 角落连通域面积 **3 个节点**，中央 **8~9 个**
- 3 个节点算质心 → 退化成单节点量化 → 抖动 **5.9~44 px**

这就是「手触定位不准 + 看着卡顿」的全部来源：不是坐标系错，不是帧率低
（实测 **112 Hz**，贴近面板 120 Hz），而是**边缘的质心样本太少**。

### 12.5 可以做的两件事

1. **降 `threshold`**（已做，`1024 → 600`）。噪声上限实测 462，600 仍有 1.3 倍
   余量，但边缘那 40% 的外围节点不再被整片切掉，连通域能从 3 个恢复到更多，
   质心的量化粒度直接变细。这是**不需要重编内核**的唯一有效手段。
2. **镜像外推质心**（未做，需重编内核）。连通域触到阵列边界时，说明接触被
   阵列截断了一半，用镜像补全再算质心。数学上能消掉「边界触点质心内偏」，
   也是唯一能改善真实边缘绝对位置的办法。



**面板侧也没有压力。** 完整笔扫描帧是 `0xCB9` = 3257 字节，而驱动解析到
`NVT_PEN_NODE_MAX = 1584`（节点 0 起于偏移 12），即 3182 字节处结束，
尾部 **75 字节从未被读取**。这一区段是不是 stylus 元数据（鸿蒙驱动能填出
`StylusPressure` / `StylusStatus`，说明它的原始帧里确实有）**尚未验证**——
要验证需要笔压在屏上时导出真笔帧（`sync = a5 5a 5a a5`），而目前 `dump_raw`
抓到的都是手指帧。留待下一轮。

## 13. 还有什么是值得移植的（2026-11-23 23:0x 盘点）

这一节回答的是「鸿蒙那边还有什么能搬过来」，所以先把**不值得搬的**排掉，
再说唯一真实的缺口在哪。

### 13.1 feature 位全表与开启率：我们的 `0x78` 并不寒酸

`thp_project_id_match_rules.xml` 的 `<description>` 里带完整位表（20 位），
是华为自己写的注释，不需要猜：

| bit | 名称 | 中文含义 |
|---|---|---|
| 0 | `EFEATURE_AFT` | 防误触 |
| 1 | `EFEATURE_UD_FP` | 屏下指纹 或 Sensorhub |
| 2 | `EFEATURE_SENSORMONITOR` | 传感器数据 |
| 3 | `EFEATURE_BLUETOOTHPEN` | 蓝牙笔 hpp3.x |
| 4 | `EFEATURE_UPDATEFW` | 长时间 IC 固件升级 |
| 5 | `EFEATURE_FP_AUXILIARY` | 指纹防伪 |
| 6 | `EFEATURE_MULTI_FREQ_NOISE` | 多频点检测 |
| 7 | `EFEATURE_PROXIMITY` | TP 替代接近光 |
| 8 | `EFEATURE_FOLD_2_TX` | Tx 左右分开走线 |
| 9 | `EFEATURE_LASER` | 激光雷达校准数据 |
| 10 | `EFEATURE_DAE_V3` | 默认启动 thp_v3（主机算峰） |
| 11 | `EFEATURE_CPU_AFFINITY` | 默认绑小核 CPU |
| 12 | `EFEATURE_CHARGER_ON_LINE` | 默认开启充电器抗干扰 |
| 13 | `EFEATURE_STORAGE` | 存数据到 oeminfo/文件系统 |
| 14 | `EFEATURE_CLOCK` | 支持切 RC 及外部晶振 |
| 15 | `EFEATURE_FP_MAXDIFF` | 指纹 MaxDiff |
| 16 | `EFEATURE_LOG_NO_LIMIT` | 日志无限制 |
| 17 | `EFEATURE_SODS` | 灭屏停手写笔 |
| 18 | `EFEATURE_XTAL_FOR_CALIBRATION` | 外部时钟校准模式 |
| 19 | `EFEATURE_RECOVERY_LOG` | 默认开 Recovery 日志 |

统计全部 **187 个机型**的开启率（同一条 `<target>` 的 `<feature>` 值）：

| bit | 项目 | 开启率 |
|---|---|---|
| 4 | UPDATEFW | **100.0%** |
| 6 | MULTI_FREQ_NOISE | **97.3%** |
| 5 | FP_AUXILIARY | 73.3% |
| 3 | BLUETOOTHPEN | 34.2% |
| 1 | UD_FP | 31.6% |
| 2 | SENSORMONITOR | 23.5% |
| 11 | CPU_AFFINITY | 10.2% |
| 13 / 15 | STORAGE / FP_MAXDIFF | 各 7.5% |
| 14 | CLOCK | 7.0% |
| 10 | DAE_V3 | 5.9% |
| 0 | **AFT 防误触** | **4.8%** |
| 7 | **TP 替代接近光** | **4.3%** |
| 9 | LASER | 1.6% |
| 8 | FOLD_2_TX | 1.1% |
| 12 | **充电器抗干扰** | **0.5%** |
| 16 / 17 / 19 | LOG_NO_LIMIT / SODS / RECOVERY_LOG | **0%** |
| 18 | XTAL_FOR_CALIBRATION | 0.5% |

**结论（重要，别再来回怀疑）**：我们 `W2599Z*` 的 `0x78` = bit3+4+5+6，
而 AFT、接近光、充电器抗干扰这些"听起来像高端增强"的位，在华为自家
187 个机型里都是个位数百分比。开 AFT 的 9 个机型 feature 全是 `0x007f`
（折叠屏，bit0..6 全开），开接近光的全是 `0x0090`/`0x00d0` 手机 ——
**这些位跟着具体硬件走，平板场景一个都用不上，不是我们少做了什么。**

唯一"绝大多数机型都有、我们也有"的是 bit6 多频点，已启用。

### 13.2 `aptouch_daemon` 和笔管理 APK 都是黑盒

- `aptouch_daemon`（81 KB，stripped，0 导出符号）里唯一有价值的是一句
  日志：`this panel do not support hostProcessing and not support aft.`
  —— 与 13.1 的统计、与 §12 的 TPP 结论三方互证。其余是
  `odm.thp.*` 属性名与 `/sys/touchscreen/{hostprocessing,daemon_version}`。
- `HwBluetoothPencilManager.apk` 名字是笔，dex 里实际大半是**键盘**：
  `HwKeyboardController`、`KeyboardMouseCrossManager`、
  `parseCoopKeyboardInfo`、`onMagneticStateChanged: not keyboard magnetic
  event`、`IPeripheralsCrossingRequest/Notify`。这是华为私有的
  「外设协同」（PeripheralsCrossing）AIDL 协议，不是标准 HID。
  **对磁吸键盘没有帮助** —— 那条路卡在 BlueZ `hog-lib.c: ccc_read_cb()`
  读 CCC 失败就放弃，答案在 BlueZ 补丁，不在鸿蒙。

### 13.3 笔的侧键：【已纠正】不是驱动缺口，是我们自己的 udev 规则屏蔽了它

初版结论是「驱动零支持，整条链是断的」。**2026-11-23 23:5x 重新查证，结论反了。**

`novatek-n9z-afe.c` 确实没有按键上报 —— 但那是因为**笔的侧键根本不走面板**，
它走蓝牙 HID。笔的完整 Report Descriptor（`/sys/class/hidraw/hidraw0/device/report_descriptor`，4096 B）里：

```
05 01 09 02 A1 01            Usage Page Generic Desktop, Usage Mouse
  09 01 A1 00                Pointer / Physical
    85 01                    Report ID (1)
    05 09 19 01 29 03        Usage Page Button, Usage 1..3      ← 三个按键
    15 00 25 01 95 03 75 01  Logical 0..1, Count 3, Size 1
    81 02                    Input (Data,Var,Abs)
    05 01 09 30 09 31        Usage X, Y
    81 06                    Input (Data,Var,Rel)               ← 相对位移
    09 38 81 06              Wheel (Rel)
09 06 A1 01                  Keyboard
  85 02 ... 19 e0 29 e7 ... 19 4b 29 70                     ← Report ID 2
06 00 FF 09 01 A1 01
  85 55 ...                  Vendor: 2B + 4×i16 + 6B
  85 57 ...                  4B
  85 58 ...                  8B
```

内核已经把三个 Button 注册成标准鼠标键，设备节点也建出来了：

```
N: "M-Pencil Mouse"    H: event11   B: EV=17 (SYN|KEY|REL)
                                       key = 0x70000 → BTN_LEFT / BTN_RIGHT / BTN_MIDDLE
N: "M-Pencil Keyboard" H: event12   B: EV=100013
```

**但它被我们自己的规则挡住了**，`/etc/udev/rules.d/79-matepad-pen-hog.rules`：

```
SUBSYSTEM=="input", ATTRS{name}=="M-Pencil Mouse",    ENV{LIBINPUT_IGNORE_DEVICE}="1"
SUBSYSTEM=="input", ATTRS{name}=="M-Pencil Keyboard", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

规则里写的原因是「HOG 把笔的 0x55 报文又解成普通鼠标/键盘，和合成 tablet 抢同一份
数据，指针乱跳、幽灵按键」。`udevadm info -q all -n /dev/input/event11` 实测确实带着
`E: LIBINPUT_IGNORE_DEVICE=1`，`libinput list-devices` 里也确实没有它。

**所以侧键在硬件→内核这一段是通的，断点在我们自己加的那条屏蔽规则。**
屏蔽本身是必要的（Report 1 的相对 X/Y 会和合成设备抢），但它是整设备屏蔽，
顺手把三个 Button 一起杀了。

**待确认的唯一未知量**：三个 Button 分别是什么。候选语义是
「Button1 = 笔尖接触 / Button2 = 侧键 / Button3 = 双击」，也可能反过来。
这只能靠一次真实按压确定，不能靠猜 —— 猜错会把每次落笔都变成侧键按下，
反而破坏书写。已部署只读探针等待自然发生（见 13.4）。

### 13.4 采数据的三件工具（已部署到设备）

| 工具 | 位置 | 用途 |
|---|---|---|
| `pen-buttons-probe.py` | `/usr/local/lib/matepad/` | **只读旁路**监听 `M-Pencil Mouse`(event11)，把 BTN_LEFT/RIGHT/MIDDLE 的按下/松开写进 `/var/log/pen-buttons.log`。不注入、不 EVIOCGRAB、不影响书写。由 `pen-buttons-probe.service` 常驻（已 enable） |
| `pen-rawcap.py` | 同上 | 停 `matepad-pen` 后用 `os.read` 抓 hidraw，**保留 report 边界**（dd 按固定 bs 会把相邻 report 粘住，report ID 错位）。finally 保证恢复服务 |
| `pen-rawanalyze.py` | 同上 | 按 report ID 分组、逐字节值域、把 `0x55` 的 4 个 `i16` 与尾部 6 字节分开统计、并找出尾部跳变时刻 |

```sh
# 侧键：什么都不用做，正常用笔即可；想看当前记录：
tail -f /var/log/pen-buttons.log

# 只看单次用笔的报文（会短暂停 pen 服务）
python3 /usr/local/lib/matepad/pen-rawcap.py 15
python3 /usr/local/lib/matepad/pen-rawanalyze.py /tmp/pen-raw.log
```

拿到日志后，映射写进 `matepad-pen.py`：在 `probe_caps()` 的 `key` 里补
`BTN_STYLUS`/`BTN_STYLUS2`，再把 event11 的 Button 转成这两个码用 `self.ui.emit()`
发出 —— 合成笔设备就同时具备「压力 + 侧键」，libinput 认成 tablet 的一部分，
绘图应用无需任何配置。

注意 `0x55` 的 4 个 `i16` 未必都是压力 —— 若某一路随倾斜单调变化而压力不变，
它就是倾斜量。这一点在拿到数据前不做假设。
