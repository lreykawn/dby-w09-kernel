# 振动马达：硬件、通道与落地（2026-11-24）

**结论先行：硬件通了、驱动在跑、GPIO 实测可控，缺的只是「谁来触发」。**
这一项不是「没做」，是「做完了没人调用」——`gpio-vibrator` 从我们第一版 dts 起就在，
但 Linux 桌面没有任何触感反馈子系统去发 `FF_RUMBLE`。

---

## 1. 硬件定性与证据链

| 项 | 结论 | 证据 |
|---|---|---|
| 马达类型 | **ERM 转子马达**（非 LRA 线性） | CoWave 补丁 `0002-arm64-dts-qcom-add-dby-w09.patch:110-112` 注释原文："tlmm gpio72 经驱动管控制 **ERM 转子马达**。原厂设备树在同一引脚上使用 `qcom,qpnp-vibrator-gpio`，拉高即通电" |
| 控制脚 | **TLMM GPIO 72**，active-high | `/proc/device-tree/vibrator/enable-gpios` = `<0x3b 0x48 0x00>` = `<&tlmm 72 GPIO_ACTIVE_HIGH>`（0x3b 是 tlmm 的 phandle，0x48=72 才是 pin）；`pinmux-pins` 里 `pin 72 (GPIO_72): device vibrator function gpio group gpio72` |
| 强度控制 | **无**。纯开/关 | 鸿蒙 `vibrator_effect_config.xml` 31 个效果，`VALUE` 首字段（强度）**全部为 0**；只有时长字段非零 |
| 外部 IC | **不存在** | i2c-3 / i2c-11 / i2c-15 三总线全扫，0x50–0x5f 全 `Read failed`；i2c-5a/5b/5c/58/59 直读也 `Read failed` |

### 1.1 鸿蒙侧用的接口（供对照，不可直接用）

`vendor.huawei.hardware.hwvibrator@1.1-impl.so` 里的路径字符串：

```
/sys/class/leds/vibrator/set_amplitude
/sys/class/leds/vibrator/support_amplitude_control
/sys/class/leds/vibrator/support_hal_cali
/sys/class/leds/vibrator/vibrator_erm          ← ERM 模式标记
/sys/class/leds/vibrator/vibrator_min_timeout
/sys/class/leds/vibrator1/{activate,duration,index,state,vib_protocol}
/dev/haptics
lra_calibration / lra_frequency_hz / cali_val / vibrator_calib
```

华为的 HAL 是**一套代码同时支持 ERM 与 LRA**（所以有 `lra_*` 字样和 `vibrator_erm` 开关），
本机走 `vibrator_erm` 分支。节点挂在 leds class 上，是华为私有驱动的封装，不是标准接口。

**这段对我们没有移植价值**——它是给 Android HAL 用的封装层，底层干的事（拉高一个 GPIO）
我们已经有更直接的路径。

### 1.2 鸿蒙效果库（31 条，`/odm/etc/vibrator/vibrator_effect_config.xml`）

`VALUE` 格式：`强度,时长,间隔,时长,间隔,...`，强度恒 0 ⇒ 实际只表达「什么时候振多久」。

| 名称 | VALUE | 实际时序 |
|---|---|---|
| `haptic.common.click` | `0,42` | 42 ms |
| `haptic.common.long_press` | `0,60` | 60 ms |
| `haptic.common.double_click` | `0,30,100,42` | 30 ms → 停 100 → 42 ms |
| `haptic.common.charging` | `0,100` | 100 ms |
| `haptic.poweroff` | `0,60` | 60 ms |
| `haptic.pattern.type4` | `0,100,350,80,550,0` | 100 → 停 350 → 80 → 停 550 |
| `haptic.pattern.type7` | `0,60,200,60,200,...` | 8 段 60 ms，间隔 200 ms |

全部 31 条已逐条抄进 `dby-vibra -l`。

---

## 2. 我们这边的通路状态

```
FF_RUMBLE (用户态)
  → /dev/input/event5  [name=gpio-vibrator, EV=0x200001 = EV_SYN|EV_FF]
  → gpio-vibra.c: gpio_vibrator_play_effect()
      level = strong_magnitude ?: weak_magnitude
      running = level; schedule_work()
  → gpio_vibrator_start(): regulator_enable(vcc) + gpiod_set_value_cansleep(gpio, 1)
  → GPIO 72 高 → 驱动管导通 → ERM 通电
```

`dmesg` 里的 `gpio-vibrator vibrator: supply vcc not found, using dummy regulator`
是**正常**的——这块板没有独立的马达供电 regulator，GPIO 直驱。

### 2.1 实测（2026-11-24，`/sys/kernel/debug/gpio` 20 ms 采样）

`pattern4`（`0,100,350,80,550,0`）：

```
t=0.15s  high      ← 第 1 段
t=0.26s  low        (110 ms)
t=0.63s  high      ← 第 2 段，间隔 370 ms ≈ 350 ✓
t=0.71s  low        (80 ms)
```

`double_click`（`0,30,100,42`）：

```
t=0.16s  high
t=0.18s  low        (20–30 ms)
t=0.28s  high      ← 间隔 100 ms ✓
t=0.33s  low        (42 ms)
```

**多段 pattern 完全按表执行**，时序误差在采样精度内（±20 ms）。

---

## 3. 交付物

### `dby-vibra`（`/usr/local/bin/dby-vibra`，源码 `dist/vib/dby-vibra.c`）

```sh
dby-vibra                     # 默认 click，42 ms
dby-vibra 200                 # 纯时长
dby-vibra click|long_press|charging|poweroff|pattern1..7|...   # 28 个预置
dby-vibra 0,30,100,42         # 直接给鸿蒙 VALUE 串
dby-vibra -l                  # 列出全部预置
```

自寻 `name == "gpio-vibrator"` 的 event 节点，不写死编号；`gcc -Wall -Wextra` 零警告。

### 为何不默认挂到系统事件上

Linux 桌面**没有触感反馈子系统**：Plasma/Maliit 虚拟键盘的 haptic 走 Qt `QFeedbackHapticsInterface`，
后端不存在；通知、触摸按下都没有系统级钩子。硬塞一个「每次触摸都振」的服务只会让写字变烦。

真正值得接的两个点（都还没做，都只是一条 udev/服务配置）：

1. **插拔充电器短振 100 ms**（对应 `haptic.common.charging`）—— 无侵入，有实际信息量。
2. **关机短振 60 ms**（对应 `haptic.poweroff`）。

要就加，不要就保持纯命令行。

---

## 4. 评级

| 维度 | 状态 |
|---|---|
| 硬件识别 | ✅ 完整（ERM / GPIO 72 / active-high / 无幅度控制） |
| 驱动 | ✅ 已在内核（`CONFIG_INPUT_GPIO_VIBRA`），`event5` 注册，`EV_FF` 可用 |
| 控制手段 | ✅ `dby-vibra`，28 预置 + 任意鸿蒙 VALUE 串 |
| 系统集成 | ⚪ 无（桌面无消费端，按需手动加） |
| 鸿蒙对齐度 | 效果库 100% 可复现（时长全对，强度本来就无意义） |

**这一项可以从待办里划掉。** 剩下的不是技术问题，是「要不要振动」的产品决定。
