# 鸿蒙 init 链 / power 配置剖析 → 顺带查出 CPU 被锁在 58%

2026-11-24 00:2x。对象：`/mnt/hm/vendor/etc/init/`（158 rc）+
`/vendor/bin/init.qcom*.sh`（8 个 BSP 脚本，全 2018-08-08 高通原件）+
`/mnt/hm/odm/etc/init/`（2 rc）。全部只读，一次 ssh，零设备侧改动。

## 0. 最重要的发现：这台平板现在跑在省电档

```
$ powerprofilesctl get
power-saver
```

`power-profiles-daemon 0.21-1ubuntu3`（Ubuntu 24.04 原件，二进制里
**没有** 任何 qcom 专属代码，`CpuDriver: qcom` 只是 `scaling_driver`
的值 `qcom-cpufreq-hw` 的显示）：

| profile | policy0（银 4 核） | policy4（金 3 核） | policy7（金+ 1 核） |
|---|---|---|---|
| **power-saver（当前）** | 1075200 | 1382400 | 1632000 |
| balanced | 1804800 | 2419200 | **2841600** |
| performance | 1804800 | 2419200 | 2841600 |
| 硬件上限（cpuinfo_max） | 1804800 | 2419200 | 2841600 |

- 省电档 = 硬件上限的 **59.6% / 57.1% / 57.4%**，正好是 PPD 上游
  "降约 40%" 的设计值，不是 bug。
- **balanced 与 performance 在本平台完全等价**（`PlatformDriver: placeholder`，
  没有 EPP/DTPF 可调），所以最好的档就是 balanced。
- 三档切换实测可逆，脚本已切回 power-saver 原状。
- 全盘 grep `/usr/local` `/etc/systemd` `/etc/xdg` `/etc/skel`：
  **我们的脚本没有一处写 power-saver**，KDE `powermanagementprofilesrc`
  也只有 DPMS/按键，没有 profile。⇒ 是用户自己（或某次托盘点击）选的，
  不是安装脚本引入的。

含义：升到 balanced 是**零风险、零重启、一条命令**，CPU 峰值从 58% 回到 100%。
这也是任务 #20（滑动提频）的**前提** —— 省电档下 policy0 的 min 最多只能抬到
1075200，怎么调都顶不出性能。

## 1. 两条"疤"的定性：都不是缺陷

### 1.1 SLPI 崩一次后自愈 —— 这就是原厂设计

鸿蒙 `/vendor/etc/init/init.hw.debug.rc`：

```
on property:ro.runmode=normal && property:ro.vendor.final_release=true
    setprop persist.vendor.ssr.restart_level "ALL_ENABLE"      # 商用版

on property:ro.runmode=normal && property:ro.vendor.final_release=false
    setprop persist.vendor.ssr.restart_level "wpss wlan slpi venus modem adsp cdsp"
                                                               # 研发版：这些做 fulldump
```

`init.qcom.rc:488` → `on property:persist.vendor.ssr.restart_level=* → start vendor.ssr_setup`，
`ssr_setup` 里 `strings` 可见 `persist.vendor.ssr.restart_level`、
`/sys/bus/msm_subsys/devices`、`%s/%s/restart_level`。

**结论：原厂对 slpi 的策略就是"崩了就重启这个子系统，不重启整机"。**
我们主线没有 `msm_subsys` 总线（高通的 `subsystem_restart` 私有驱动，主线不收），
用的是标准 `remoteproc`：

```
remoteproc0  slpi  running  recovery=enabled
remoteproc1  adsp  running  recovery=enabled
```

`recovery=enabled` 与 `ALL_ENABLE` 语义等价。所以 SLPI 崩一次后自愈，
**是策略正确的表现，不是异常**。`err_qdi.c:1038 EX:sensor_process` 是 SLPI
固件内部异常，即便拿到原厂内核也改不了（固件二进制闭源）。

**不需要修，也不需要再挖。**

### 1.2 `a6f8800.usb port-1 HS-PHY not in L2` —— 一行诊断打印

来源 `drivers/usb/dwc3/dwc3-qcom.c:338-370`：

```c
static int dwc3_qcom_suspend(struct dwc3_qcom *qcom, bool wakeup)
{
	for (i = 0; i < qcom->num_ports; i++) {
		val = readl(qcom->qscratch_base + pwr_evnt_irq_stat_reg[i]);
		if (!(val & PWR_EVNT_LPM_IN_L2_MASK))
			dev_err(qcom->dev, "port-%d HS-PHY not in L2\n", i + 1);
	}
	clk_bulk_disable_unprepare(qcom->num_clocks, qcom->clks);   /* 照样关 */
	...
	qcom->is_suspended = true;                                   /* 照样 suspend */
	return 0;
}
```

- 它 **`dev_err` 之后照样关时钟、照样完成 suspend、返回 0**。不阻塞、不回滚。
- 含义：HS PHY 在 suspend 前没被 dwc3 core 置于 L2（USB2 低功耗态）。
  典型原因是 host 模式下 hub 状态没走到 U3/L2，或 gadget 已拔出。
- `a6f8800.usb` 是第二个控制器（USB1，HS-only），supplier 里只有 `power`，
  没有 phy —— 与 `a600000.usb`（挂 `phy-88e3000` / `phy-88e8000`）不同。
- 这三行是上游主线代码，不是我们引入的。

**定性：无害的功耗提示，不是功能故障。** 真要量化影响只能上 USB 功耗计
（`dby-fg` 无 `charge_counter`，软件测不出）。

### 1.3 顺带排除了一个假设

记忆里怀疑"华为给某些 regulator/clk 设了 always-on，所以我们的休眠行为不同"。
全盘搜完 **零命中**：

```
$ grep -rnE "regulator|always_on|pmic" /mnt/hm/vendor/bin/*.sh
init.qcom.early_boot.sh:586:# allow system_graphics group to access pmic secure_mode node
```

`init.qcom.sh` 里对 `/sys/module` 的写入只有 printk 等级；
`early_boot.sh` 对 `/proc/sys` 零写入。
rc 里对 `/sys` 的写入全集中在 `/sys/kernel/debug/tracing/*`（调试用）。

**⇒ 原厂也不靠 init 脚本做 always-on 之类的 hack，这条路没有可偷的配置。**
（真正的 always-on 在 dtb 的 `regulator-always-on` 里，而鸿蒙没有 boot/dtbo 分区，
dtb 不可得 —— 见上一轮结论文档。）

## 2. 拿到的东西：原厂 kona 调参表（供后续参考）

`/vendor/bin/init.qcom.post_boot.sh` 6238 行（2018 高通 BSP 原件），
第 5669 行起是 `"kona")` 分支 —— kona = SM8250 平台代号，就是本机。

```
# core_ctl（WALT 调度，主线没有，不可搬）
cpu4/core_ctl: min_cpus=2 busy_up=60 busy_down=30 offline_delay=100 task_thres=3
cpu7/core_ctl: min_cpus=0 busy_up=60 busy_down=30 offline_delay=100 task_thres=1
cpu0/core_ctl/enable=0                                     # 银核不关核

# 迁移门限（WALT sched_upmigrate/downmigrate，主线无）
95 95 / 85 85 ; group: 100 / 85 ; sched_walt_rotate_big_tasks=1

# cpuset
background / system-background = 0-3

# schedutil
policy0: hispeed_freq=1248000(rev2.0/2.1) 或 1228800, scaling_min_freq=691200
policy4: hispeed_freq=1574400
policy7: hispeed_freq=1632000(rev2.0/2.1) 或 1612800
policy0/4/7: up/down_rate_limit_us=0, pl=1

# input boost（msm_performance，主线无）
cpu_boost/input_boost_freq="0:1324800"; input_boost_ms=120

# bus-dcvs（msm bus devfreq，主线无）
cpu-cpu-llcc-bw: zones 4577 7110 9155 12298 14236 15258, max=14236
cpu-llcc-ddr-bw: zones 1720 2086 2929 3879 5161 5931 6881 7980, max=6881
sample_ms=4 io_percent=50~80 hist_memory=20 hyst_length=10 down_thres=30
up_scale=250 idle_mbps=1600 polling_interval=40
```

**可搬的只有一条**：原厂银核 `scaling_min_freq = 691200`，我们现在 **300000**
（SM8250 最低档 300000 / 403200 / 518400 / 614400 / 691200）。
原厂不用 300–614k 这几个最低档，推测是效率太差（跑得慢反而耗电更多、唤醒延迟大）。
这条属"可选调优"，收益不确定，未改。

其余（core_ctl / WALT / input_boost / bus-dcvs）全是高通私有框架，
主线内核没有对应 sysfs，**整段不可搬**。这也解释了为什么 Android 的
滑动体验参数搬不过来 —— 它是 WALT + msm_performance 的产物。

## 3. 我们自己的 suspend 现状

```
$ cat /sys/power/suspend_stats/success /sys/power/suspend_stats/fail
0
0
```

**本次启动（11-23 22:15 起）从未 suspend 过**，所以 `not in L2` 那三行在
当前 boot 里不存在（`journalctl -k -b 0` grep 零命中）。
记忆里那两条疤来自更早的 boot；当前内核（`7.2.10-dby-w09`）**尚未做过 suspend 测试**。

## 4. 结论

| 项 | 判定 |
|---|---|
| SLPI 崩后自愈 | ✅ 与原厂 `ALL_ENABLE` 策略等价，正确行为，**不修** |
| `port-1 HS-PHY not in L2` | ⚪ 上游诊断打印，不影响 suspend 流程，**无害** |
| regulator/clk always-on hack | ❌ 原厂也没有，**排除此假设** |
| post_boot kona 调参表 | 🟡 除 `scaling_min_freq` 外全是高通私有框架，**不可搬** |
| **power-saver 锁 58% 性能** | 🔴 **真问题，一条命令解决** |

## 5. 建议动作

```sh
powerprofilesctl set balanced     # 立即生效，不需重启，随时可切回
```

切完后 policy0/4/7 的 `scaling_max_freq` = 1804800 / 2419200 / 2841600。
这也是后续做 #20（滑动提频）的前提条件。
