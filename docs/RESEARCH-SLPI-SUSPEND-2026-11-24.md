# 深睡实测 + SLPI 每次 resume 必崩 → 已修

2026-11-24 00:17–00:25。四次休眠实验，全部只读观测 + 一次脚本改动。
设备：`7.2.10-dby-w09`（#97 之后的固化内核）。

## 0. 一句话

**深睡本身是好的，但每次 resume 时 SLPI 都会 panic 一次，而这次 panic 会把系统
从 suspend 里拽醒——25 秒的休眠实测只睡到 10 秒。已改成"睡前停 SLPI、醒来再起"，
实测睡满 37 秒、零崩溃、传感器 8 秒内全部恢复。**

## 1. 深睡能力：本来就没问题

```
$ cat /sys/power/mem_sleep
s2idle [deep]                    # 当前生效的是 deep（真 DRAM 自刷新），不是 s2idle
$ cat /sys/power/suspend_stats/success /sys/power/suspend_stats/fail
2  0                             # 四次实验累计，failed_* 全为 0
```

第一次 `rtcwake -m mem -s 30`：

```
T0 00:17:06  rtc_epoch=1795450627
T1 00:17:41  rtc_epoch=1795450661     ← +34 秒（要求 30）
PM: suspend entry (deep)  ...  PM: suspend exit
success=1 fail=0   failed_suspend/failed_resume/failed_noirq 全 0
```

`rtcwake` rc=0、RTC 时间真的走了 34 秒、CPU 全部 killed 后重新 boot ——
**这是真睡眠，不是假 suspend**。

（`/sys/power/suspend_stats/last_hw_sleep` 在本内核不存在，那是 Ubuntu 加了
`CONFIG_PM_SLEEP_DEBUG` 才有的字段，我们没编。判据改用 RTC epoch 差值。）

## 2. 真正的问题：SLPI 每次 resume 必崩

两次休眠，两次崩溃，`err_qdi.c:1038 EX:sensor_process`，**100% 复现**：

| 次数 | 要求睡 | 实际睡 | SLPI crash | 崩溃里的错误码 |
|---|---|---|---|---|
| #1 | 30 s | 34 s | 1 | `frpc_dsp:0x74` |
| #2 | 25 s | **10 s** | 1 | `frpc_dsp:0x73` |

完整日志：

```
11月 24 00:17:39 matepad kernel: qcom_q6v5_pas 5c00000.remoteproc: fatal error received:
    err_qdi.c:1038:EX:sensor_process:0x1:frpc_dsp:0x74:PC=0xb20899ec
11月 24 00:17:39 matepad kernel: remoteproc remoteproc0: crash detected in slpi: type fatal error
11月 24 00:17:39 matepad kernel: remoteproc remoteproc0: handling crash #1 in slpi
11月 24 00:17:39 matepad kernel: remoteproc remoteproc0: recovering slpi
11月 24 00:17:39 matepad kernel: remoteproc remoteproc0: stopped remote processor slpi
11月 24 00:17:39 matepad kernel: remoteproc remoteproc0: remote processor slpi is now up   ← +344 ms
```

### 2.1 两个同源打印，都不是根因

**`PDM: service 'sensor_process' crash`** —— 来自 `drivers/soc/qcom/qcom_pd_mapper.c:223`
的 `qcom_pdm_pfr()`（**PFR = Platform Failure Report**）。它只是**接收** SLPI 通过
SERVREG_LOC_PFR_REQ 上报的"我有个 service 崩了"，回一个 SUCCESS 就完事。
**它是信使，不是凶手。**

**`Handover signaled, but it already happened`** —— `drivers/remoteproc/qcom_q6v5.c:168`，
`q6v5->handover_issued` 已为 true 时重复收到 handover IRQ。只影响一条日志，
`return IRQ_HANDLED` 照常返回。次要不一致，降级。

### 2.2 崩溃会打断睡眠（关键）

第二次实验：`rtcwake -m mem -s 25`，但 `rtc_epoch` 只走了 **10 秒**。
`suspend_stats/success` 仍然 +1、`fail` 仍为 0 —— 内核认为"成功"，
因为 suspend 流程本身没出错，是**别的东西中途把它唤醒了**。

时序对得上：crash 时间戳 `00:20:09` = suspend 进入后 1 秒。
crash → remoteproc recovery（stop + 重新 request_firmware）需要 AP 参与 →
这次 recovery 把系统从 suspend 里拉了出来。

**这就是"合盖放一晚耗电"的候选解释之一**：`matepad-suspend` 有
"background wake → 再睡"的循环（`MATEPAD_DARK_WAKES=360`），
每次 SLPI 崩都算一次 background wake，一次一次重睡，
最坏情况 360 次后放弃、整夜不睡。

（第一次为什么睡满 34 秒？推测 crash 落在了 resume 之后而非窗口内，
两次的 `frpc_dsp` 错误码也不同（0x74 / 0x73）。这一点未完全确定，
但"停 SLPI 后彻底不崩"是可复现的硬事实。）

## 3. 决定性实验：先停 SLPI，再睡

```
echo stop > /sys/class/remoteproc/remoteproc0/state     # slpi → offline
rtcwake -m mem -s 25
echo start > /sys/class/remoteproc/remoteproc0/state
```

结果：

```
rtc0=1795450900 (00:21:39) → rtc1=1795450931 (00:22:10)
>>> 实际睡眠秒数 = 31 <<<                  ← 睡满了（25 秒要求 + 停/起开销）
近 2 分钟 fatal: 0                         ← 零崩溃
slpi after start: running
```

**因果闭环：不停就崩、崩了就打断睡眠；停了就睡满、就零崩溃。**

## 4. 修复：`matepad-suspend` 睡前停 SLPI、醒来再起

改的是 `/usr/local/sbin/matepad-suspend`（`systemd-suspend.service` 的 ExecStart
被 drop-in 换成了它，所以标准 `systemd-sleep` 的 `/etc/systemd/system-sleep/`
钩子根本不会执行 —— 改那里是白改）。

**before 段**（`mkdir -p $S` 之后）：

```sh
slpi_rproc=
for d in /sys/class/remoteproc/remoteproc*; do
	[ -e "$d/name" ] || continue
	[ "$(cat "$d/name" 2>/dev/null)" = slpi ] && { slpi_rproc=$d; break; }
done
if [ -n "$slpi_rproc" ] && [ "$(cat "$slpi_rproc/state" 2>/dev/null)" = running ]; then
	echo stop > "$slpi_rproc/state" 2>/dev/null
	touch $S/slpi
	log "SLPI stopped for suspend"
fi
```

**after 段**（USB 重绑之前）：

```sh
if [ -e $S/slpi ]; then
	dby-rproc-start slpi >/dev/null 2>&1
	log "SLPI restarted (...)"
fi
```

两处设计要点：

1. **不硬编码 `remoteproc0`** —— 编号按 probe 顺序分配，SLPI 启用后 0 号才是 slpi，
   写死会在某些启动顺序下把 ADSP 当 SLPI 停掉（`dby-rproc-start` 开头就写了这个坑）。
2. **用现成的 `dby-rproc-start`** 做启动：它按名字找、幂等（running 就不动）、带 20 秒重试。

## 5. 完整流程实测（走真实 `matepad-suspend`）

```
$ MATEPAD_DARK_WAKES=0 MATEPAD_RESLEEP_S=2 /usr/local/sbin/matepad-suspend
matepad-suspend: SLPI stopped for suspend
matepad-suspend: screens off (0)
matepad-suspend: panel off
matepad-suspend: resume:  (pm8941_pwrkey=8 -> pm8941_pwrkey=8 )
matepad-suspend: 1 background wakes: staying awake
matepad-suspend: SLPI restarted (/sys/class/remoteproc/remoteproc0 -> running)

T0 1795451064 → T1 1795451101    睡了 37 秒（要求 35）
crash_total 保持 2（没有新增）   本次 fatal = 0
```

醒来后：

```
matepad-sensord: SEE service went away (SLPI restart?)    00:25:0x
matepad-sensord: accelerometer on                          00:25:06
matepad-sensord: ambient light sensor found                00:25:07
matepad-sensord: magnetometer found                        00:25:08
SensorProxy: AccelerometerOrientation = "right-up"   LightLevel = 103
DSI-1 crtc=crtc-0 active=1   backlight=838   Output: DSI-1 enabled
```

**传感器 8 秒内全部恢复，屏幕正常点亮，SLPI 与 ADSP 都 running。**

`matepad-sensord` 那句 `SEE service went away (SLPI restart?)` 是当初就写好的
容错逻辑，注释都点明了"SLPI restart?" —— 这次正好用上，不需要改。

## 6. 附带发现

1. **`/sys/kernel/wakeup_reasons/` 在我们内核里不存在。**
   `matepad-suspend` 里 `head -c 100 /sys/kernel/wakeup_reasons/last_resume_reason`
   那两行**一直在读空**，日志里 `resume:` 后面永远是空白。
   要修得编 `CONFIG_QCOM_WAKEUP_REASONS`（或对应驱动）。现在只能靠
   `pm8941_pwrkey` 的中断计数判断"是不是用户按的"。
2. **`power-profiles-daemon` 是我们自己的二进制**：
   `/etc/systemd/system/power-profiles-daemon.service.d/` 把 ExecStart 换成了
   `/usr/local/libexec/loa/power-profiles-daemon`（带 qcom CPU/GPU 驱动的那份）。
   所以我上一轮查 Ubuntu 原包「找不到 qcom 代码」是查错了对象 —— 但
   `balanced ≡ performance`、`power-saver = 58%` 的实测数值不受影响。
3. **`/var/log/dby-suspend/` 是空的** —— 本次 boot 之前从没走过 `matepad-suspend`，
   所有历史休眠都是直接 `echo mem` 或用别的方式。这意味着休眠后自愈那套逻辑
   （WiFi 重绑、声卡路由）这次之前没有被真正跑过。

## 7. 结论

| 项 | 判定 |
|---|---|
| 深睡能否进 DRAM | ✅ 能，`mem_sleep=[deep]`，RTC 时间对得上，34/31/37 秒实测 |
| suspend 流程 | ✅ 干净，`failed_*` 全 0 |
| SLPI 每次 resume 崩 | ❌ 真 bug，2/2 复现，且会打断睡眠 |
| 修复 | ✅ 已改 `matepad-suspend`，实测睡满 37 秒零崩溃 |
| 传感器代价 | ⚪ 唤醒后 8 秒恢复（与崩溃恢复时间相同，无额外损失） |
| `port-1 HS-PHY not in L2` | ⚪ 仍是诊断打印，无害（见 INIT-POWER 报告） |

**备份**：`/usr/local/sbin/matepad-suspend.bak-1124-0030`（改动前原件）。
撤销只需 `cp` 回去，不需要动内核。

**下一步建议**：真正验证"合盖一整夜"是否不再反复唤醒。
这需要用户合盖放一段时间，读 `/var/log/dby-suspend/` 前后快照对比
（但 `MAX_DARK` 计数没有落盘，得看 kernel log 里 `PM: suspend entry` 的次数）。
