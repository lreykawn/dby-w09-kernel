# 显示子系统审计 — 2026-11-24

对象：DBY-W09（MatePad 11，SM8250），面板 ID `290` = CSOT `290_20d`，
1600×2560@120。鸿蒙侧数据全部从本机 `/mnt/hm` 直接读取（`/mnt/hm/{odm,vendor,hw_product}`
是 Android 分区的只读挂载），Linux 侧数据全部为实机实测。

## 一句话结论

**亮度和刷新率早就对齐甚至更优；真正的缺口只有一个 —— 自动亮度。而且它错了两层：
曲线用对数近似（不是华为 LABC 表），而且没做驱动 CIE 曲线的逆变换，中间档实际
只有满亮度的 4%，比鸿蒙暗 5.5 倍。两处都已修，现在与鸿蒙逐档对齐（104 lux → 电平 223）。**
色温/护眼 KDE 自带等价能力（Night Color），只是没开；补了一个 CLI 开关。

## 1. 亮度链路

### 硬件与量程

| 项 | 鸿蒙 | Linux 现状 | 判定 |
|---|---|---|---|
| 背光 IC | RT8555，i2c 0x31 | 同（`drivers/video/backlight/rt8555_bl.c`） | ✓ |
| 寄存器位宽 | 10-bit，`0x04`(7:0)+`0x05`(9:8) | 同 | ✓ |
| 面板 bl-min/max | 30 / 3932（12-bit，0–4095） | `RT8555_LEVEL_MIN=8` / `MAX=982`（10-bit）= 32 / 3928 | ✓ 差 0.1% |
| 峰值亮度 | 500 nit（`ActualMaxLuminance`），HBM 540 | 同硬件，level 982 | ✓ |
| 最暗 | 30/4095 = 0.73% | level 8 = 0.78% | ✓ |

实测寄存器：`level 982` 时 `0x04=0xd6, 0x05=0x03` → `0x3d6` = 982。**满量程真的到位。**

### 亮度曲线

驱动里已实现 CIE 1931 lightness 校正（`rt8555_level()`），线性电流 + 感知均匀，
和鸿蒙 lcd_kit 的做法等价。**这块不用动。**

### 自动亮度 —— 唯一的真缺口

鸿蒙的 LABC 原表（`hw_product/etc/xml/lcd/LABCConfig_290_20d_VIDEO_1600_x_2560.xml`，
`<BrightenlinePoints>`，y 轴 0–2000，2000 = 面板 bl-max = 我们的 982）：

```
0→2    5→5    10→19   20→89   30→200  100→439
500→739  1000→989  3000→1000  4000→2000  10000..40000→2000
```

换算成百分比后和旧实现的差距：

| lux | 鸿蒙 LABC | 旧对数曲线 | 偏差 |
|---|---|---|---|
| 1 | 0.15% | 15% | **亮 100 倍** |
| 10 | 1.0% | 32% | 亮 32 倍 |
| 100 | 22% | 54% | 亮 2.5 倍 |
| 1000 | 49% | 77% | 亮 1.6 倍 |
| 4000 | 100% | 87% | 略暗 |

旧实现还叠了两道下限：`lux_to_pct()` 里硬编码 `pct < 10 → 10`，
以及 `bl_min = bl_max * min_pct / 100`（`min_pct=6` → level 61）。
两者合起来让**屏幕在任何环境下都不可能低于 6%**，夜里必然发亮。

**修复**（`dist/sensors/matepad_autobright.c`）：

1. 新增 `labc_curve[]` + `labc_pct()`，逐点线性插值，`y/2000*100`。
2. `lux_to_pct()` 默认走 LABC；`curve = log` 时才用旧的对数公式（向后兼容）。
3. 硬下限 `10% → 0.1%`；`min_pct` 默认 `6 → 1`。
4. 旧配置（无 `curve` 键）自动迁移 `min_pct=1`，否则升级后仍被 61 卡住。
5. `absorb_manual()` 的基准值同步改用 `labc_pct()`，用户手调亮度仍能被学习。

实测（**注意这是第二版，第一版算错了，见下**）：**104 lux → sysfs 554 → RT8555 电平 223**，
与鸿蒙 `439/2000×982 = 215` 一致。

### ⚠ 第一版为什么暗了 5.7 倍（2026-11-24 01:00 修正）

第一版把 LABC 百分比**直接写进 sysfs**，并把它当作电压平（`pct × 1023`），于是 96 lux 得到
`brightness = 216`，报告里就写了"level 216"。**这个数是 sysfs 值，不是电平。**

驱动 `rt8555_bl.c` 的 `rt8555_level()` 还会再套一次 **CIE 1931 lightness**：

```
lightness = brightness/1023×100
Y = ((lightness+16)/116)³           (L* > 8 时)
level = 8 + Y×974
```

`brightness = 216` → `lightness = 21.1` → `Y = 3.2%` → **level = 39/982（4%）**。
而鸿蒙同光照下是 `439/2000×982 = 215`。**曲线被套了两次，实际暗 5.5 倍**，用户连说两次"太暗"。

**正确做法**：本文件里所有百分比改成"**光通量占满量程的比例**"，进出各做一次变换：

- `pct_to_bl(pct)` —— `L* = 116·∛y − 16`，`brightness = L*/100 × bl_max`（`y ≤ 0.008856` 时走驱动
  的线性段 `y×9.033×bl_max`）。这是 `rt8555_level()` 的精确逆。
- `bl_to_pct(bl)` —— 反向，用于 D-Bus `Backlight`、KCM 显示、`absorb_manual()` 和 `last_pct` 记录。
- `bl_min` 从 `bl_max×min_pct/100` 改成 `pct_to_bl(min_pct×0.1)`（`min_pct` 单位变成 0.1% 光）。
- 曲线归一回 **2000**（鸿蒙原值），不再需要之前那个 1200 的补偿。

结果：104 lux → `pct_to_bl(22.05%) = 554` → 驱动 → **level 223**，与鸿蒙对齐。

教训：**背光 sysfs 的值不等于亮度**。这个面板的驱动带 CIE 曲线，任何"给百分比"的上层
（自动亮度、脚本、KCM）都必须做逆变换，否则中间档会比满亮暗一个数量级。验证必须看
`0x04/0x05` 寄存器或按驱动公式反算，不能看 `brightness` 文件。

服务 `matepad-autobright.service` 已在跑，KCM（系统设置面板）接口未变。

## 2. 刷新率

`kscreen-doctor -o`：`1600x2560@120*! / @60 / @30`，当前 120。
`state` 里 mode 是 `120 584849 1600 1644 1684 1724 2560 2586 2590 2827`，
像素时钟 584849 kHz ÷ (1724×2827) = 120.0 Hz —— 真的在跑 120。

鸿蒙侧 `hw_product/etc/prop/local.prop`：`hw_mc.settings.refresh_rate_seenable=false`，
**设置里根本没有刷新率开关**，只有 HWC 的 `vendor.display.enable_optimize_refresh=1` 自动切。
我们手动三档，比鸿蒙多一个能力。

`Vrr: incapable` —— 面板不支持可变刷新率，鸿蒙同样没有。一致。

## 3. 色温 / 护眼

鸿蒙的实现（`hw_product/etc/display/effect/algorithm/eyeprotection_290_*.xml`）
是一张按环境光索引的 **RGB 增益表**，暖端 `RgbGammaLut = 1.0,0.93,0.63`，
由 DPU 的 3D LUT / GMP 块执行（`ro.config.colorTemperature_3d=true`）。

Linux 侧现状：
- DPU **硬件支持 CTM**（`dpu_crtc_setup_cp_blocks()`，`CONVERT_S3_15`），
  但 `state` 里 `color-pipeline=0`，KWin 没启用任何色彩管线。
- KWin 5.27 自带 Night Color：`org.kde.NightColor` / `/ColorCorrect` /
  `org.kde.kwin.ColorCorrect`，`available=true`。

两者都是"按黑体色温算 per-channel 增益"，效果等价。实测 `preview 4000`
能把 `currentTemperature` 打到 4000，屏幕立即变暖。

新增 `dist/display/dby-eyecare`：
```
dby-eyecare on [K]     # 默认 4000K，写 kwinrc + preview 立即生效
dby-eyecare off
dby-eyecare status
```

4000K 的 RGB 增益是 `1.000, 0.807, 0.651`，对比鸿蒙暖端 `1.0, 0.93, 0.63`：
**蓝通道削减对齐（0.651 vs 0.63），绿通道我们压得更多**（0.807 vs 0.93）。
原因是 Night Color 走黑体轨迹，鸿蒙是"保绿减蓝"的定制滤镜。护眼目的达到，
色偏略黄。要精确复刻得自己写 KWin 效果，性价比低。

注意：KWin 5.27 **只在启动时读 `[NightColor]`**，`reconfigure` 不会让 `enabled`
变 true。所以工具用 `preview` 保证当前会话立即生效，`kwinrc` 保证下次登录。
实测关闭后 `enabled=false, running=false, live 6500`，屏幕回正常色。

## 4. 其余维度

| 维度 | 鸿蒙 | Linux | 结论 |
|---|---|---|---|
| **HDR** | `DE_FEATURE_HDR10`（tone map 到 SDR 面板），4000K 级 GMP LUT | 播放器侧 tone mapping（mpv `--target-peak=500`） | 面板 500nit IPS 无 HDR 认证，**等价，无需做** |
| **色彩模式** | 鲜艳/标准（`colormode.xml`，GMP 2MB LUT） | 无 | 缺口，优先级低 |
| **阅读模式** | `reading_global.xml` 全局黑白 | 无 | 缺口，需 KWin 效果，优先级低 |
| **Deep dim / 2nit** | `XnitConfig`：`ExpectedMinLuminance=2`，XCC 系数 0.74–0.90 | level 8 = 原厂 bl-min | **等价**（原厂 30/4095 就是 0.73%） |
| **DC 调光** | 无配置，纯 PWM | 纯 PWM | 一致 |
| **DPI/缩放** | `ro.sf.lcd_density=400`，`hw_orientation=90` | `Scale: 2.25`，`Rotation: 8` | 等价 |
| **自动色温** | `ambientCT.xml` SmartCCT（lux→CCT 表） | 未接 | 缺口，可选用 ALS 的 3771K |

## 5. 剩余待办

1. **夜间实感确认** —— 曲线换了之后暗环境明显变暗（96 lux：552→216），
   需要用户主观确认是否舒服，不合适就调 `scale`（KCM 滑块，50%–150%）。
2. **阅读模式（全局黑白）** —— 可做 KWin shader 效果，工作量中等。
3. **色彩模式（鲜艳/标准）** —— 需要 GMP LUT 或 shader，优先级低。
4. **自动色温**（跟随 ALS 的 CCT 3771K）—— 可选，会让屏幕持续变色，需用户同意。
5. **重启后验证 kwinrc 持久化** —— 当前 `Active=false`，下次登录应保持关闭。

## 附：鸿蒙侧数据落点

已拷入 `dist/harmony/acdb/` 的是音频。显示相关仍在分区的只读挂载里，
需要时可直接读：
```
/mnt/hm/odm/etc/display/effect/{algorithm,displayengine}/
/mnt/hm/hw_product/etc/display/effect/
/mnt/hm/hw_product/etc/xml/lcd/LABCConfig_290_20d_VIDEO_1600_x_2560.xml
/mnt/hm/hw_product/etc/prop/local.prop
```

---

## 补充（2026-11-25 03:2x）：亮度记忆「每次开机都是 100%」的真因

用户报「每次开机 100%」。日志（`journalctl -b | grep autobright`）给出一条很硬的线索：

```
03:06:20 systemd-backlight 恢复保存值 532
03:06:33 autobright: automatic brightness off, scale 111%, watching the boot writes
03:06:40 autobright: backlight settled at 1023/1023 after 6.4 s, taking over
03:06:40 autobright: restore manual brightness 58%
03:06:52 autobright: manual brightness 79% remembered
```

两件事：

1. **会话启动时会有人把背光写成满亮**（`settled at 1023/1023`，而 systemd 刚恢复的是 532）。
   `kwin_wayland` 在 03:06:28–31 初始化 DRM，autobright 03:06:33 才起（`After=graphical.target`），
   所以那次写入发生在守护启动之前。KDE 侧 `powermanagementprofilesrc` 里根本没有
   `[AC][Brightness]` 组，powerdevil 重启也不改亮度（实测：杀掉重启，400 一直是 400），
   所以不是 powerdevil；归到 KWin 的 DRM 初始化最吻合。
2. **`last_pct` 的存/取换算不对称**（这才是根因）：

   | 路径 | 用的函数 | 口径 |
   |:--|:--|:--|
   | 开机恢复 | `pct_to_bl(last_pct)` | **CIE 1931**（感知） |
   | 记住用户手调 | `actual * 100 / bl_max` | **线性** |

   两个方向不互逆。旧二进制实测：背光 933 存成 `last_pct = 91`（线性），400 存成 39。
   于是一次往返就变亮：存 67 → 恢复 `pct_to_bl(67)` = 875（线性 86）→ 下次存 86 →
   恢复 960 → 965 → 1000 → 1013 → **钉在 1023**。几轮之后每次开机都是满亮。

### 改了什么（`dist/sensors/matepad_autobright.c`）

1. 记忆改用 `bl_to_pct()`，与 `pct_to_bl()` 互为逆运算 —— 一次往返恒等。
2. 开机 15 s 内把背光写成满亮**不当作偏好**（日志 `ignoring a boot-time jump to 100%`），
   并且不放手：把 `manual_restored` 清掉，主循环立刻改回偏好值（否则屏幕就亮着）。
3. `BOOT_SETTLE_MS` 6000 → **1500**：那次满亮写入在 KWin 起来时已完成，6 s 白亮没必要。
   真有人在这期间拖滑块，计时会跟着重置，不会抢。

### 实测（设备上，新二进制）

| 操作 | 结果 |
|:--|:--|
| 连做 4 次「写满亮 + 重启服务」 | 背光 688 / 688 / 688 / 688，`last_pct` 一直 37 |
| 用户设 300（低段）→ 3 次模拟开机 | 301 / 301 / 301 |
| 用户设 686（中段）→ 3 次模拟开机 | 688 / 688 / 688 |
| 重启后 1 s 内被写 1023 | 日志 `ignoring … restoring 37%`，2 s 后回到 688 |

**迁移**：现场 `last_pct` 已被抬高到 79（线性口径），按真实值改为 37
（`bl_to_pct(687) = 37`，`pct_to_bl(37) = 688`）。备份在 `/etc/matepad/autobright.conf.bak-1125`，
旧二进制留在 `/usr/local/sbin/matepad-autobright.old`。
