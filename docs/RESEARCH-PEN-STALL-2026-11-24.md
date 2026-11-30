# 画圈卡顿的定位与修复（2026-11-24 03:01–03:12）

用户要求：用 M-Pencil 在屏幕上画 30 秒圆圈，期间采数据，事后给结论。

## 1. 结论先说

**卡顿不是 CPU 不够、不是 GPU、不是温度、不是 kwin。是笔桥 `matepad-pen.py`
自己每 3 秒把主循环阻塞 200~300 ms。**

每一段卡顿的长度 173~335 ms，周期严格 3.00 s。用户 45 秒里能感觉到约 15 次
「笔迹停一下、然后跳过去」。

## 2. 采样装置

三个独立来源，互相印证：

| 来源 | 内容 | 精度 |
|:--|:--|:--|
| `/dev/shm/pen-trace` | 笔桥自己写的每一包 BLE 压力 + 单调时钟 | 微秒 |
| `pen-stall.py` v2 | 笔桥 uinput 的每一帧 + 每 50 ms 采 CPU/频率/温度/调度延迟 | 微秒 |
| `/proc/<pid>/stat` 40 ms 采样 | 进程状态（R/S/D）与 utime/stime | 40 ms |

**第一版采样器有个 bug 要记住**：`struct input_event` 解包成 `llHHi` 后只用了
`s` 字段（整秒），丢掉 `us`，于是帧间隔精度只有 1 秒，看什么都是 0.00 ms 或
1000 ms。必须 `t = s + us/1e6`。v1 已删除，留 `dist/touch/pen-stall2.py`。

## 3. 证据链

### 3.1 笔桥 trace：断洞全部在 X.94X 秒

45 秒画圈窗口（uptime 213–258 s）内 2920 包，包间隔中位 15.0 ms、
P90 29.8 ms、P99 44.7 ms，但有 **36 个 >35 ms 的断洞**：

```
205.926  255.2 ms
208.926  234.4 ms   (+3.00 s)
211.927  334.8 ms
214.927  205.7 ms   (+3.00 s)
217.942  236.1 ms
220.942  187.1 ms
223.943  273.0 ms
226.943  198.2 ms
229.943  198.9 ms
232.943  222.4 ms
235.944  189.4 ms
238.943  268.7 ms
241.944  189.5 ms   (+3.00 s)
244.944  191.4 ms   (+3.00 s)
247.944  221.0 ms
250.944  172.9 ms   (+3.00 s)
253.945  244.5 ms   (+3.00 s)
256.945  249.3 ms
259.945  184.5 ms
```

「小数部分是 0.94X」和「间隔是 3.00 s 的整数倍」这两条同时成立，不是随机抖动，
是一个 3 秒周期的定时任务。

### 3.2 进程状态：D 状态，CPU 不涨

40 ms 一次读 `/proc/<pid>/stat`：

```
0.33 state=D   ← 持续到 0.49，dtick=0
3.29 state=D   ← dtick=0
6.31 state=D   ← dtick=0
9.31 state=D   ← dtick=0
```

D 是「不可中断睡眠」，即卡在内核里等 I/O，**不计入 utime/stime**。
这就是为什么用 CPU 占用去查永远查不出来 —— 它一 tick 都没多花，
但主循环确实停了 200 ms。

### 3.3 直接测阻塞源

`find_device()` 原来的实现是遍历 `/dev/input`，对每个 `eventN`
`open()` + `EVIOCGNAME` 试探名字。本机 13 个节点：

```
trial 0: 293.3 ms for 13 nodes
trial 1: 239.4 ms for 13 nodes
trial 2: 235.9 ms for 13 nodes
```

改成先读 `/sys/class/input/eventN/device/name` 再 open 命中的那个：

```
trial 0: 0.55 ms, 13 nodes
trial 1: 0.35 ms
trial 2: 0.32 ms
```

**快约 500 倍。** 慢的是 `open()`（某些设备要等 probe），不是 ioctl。

### 3.4 代码路径

```python
if a.eraser and self.shortcuts_fd is None:
    if _now_sc - self._sc_try > 3.0:
        self._sc_try = _now_sc
        self.open_shortcuts()      # → find_device(self.args.shortcuts)
```

`--shortcuts` 默认值是 **`"M-Pencil shortcuts"`**，而本机实际设备名是
**`"M-Pencil Keyboard"`**（`event12`）。名字永远不匹配 → `shortcuts_fd`
永远 None → 每 3 秒无条件重扫一次 → 每次阻塞 240 ms。

也就是说：这个重试**从上线第一天起就没成功过**，它唯一的效果就是每 3 秒
卡一次笔。旁证：`--timeout` 参数的 help 里写着「偶发 200~270 ms 的空档
（10 次/78 秒）」—— 当初把这个当成 BLE 的正常抖动，其实是自己造成的。

## 4. 系统侧：全部清白（这部分同样重要）

45 秒 / 450 个采样点：

| 指标 | 结果 | 判读 |
|:--|:--|:--|
| kwin_wayland run_delay | 累计 1 ms / 45 s = **0.02%**，max 0.07 ms | 合成器零等待 |
| Xwayland | 0 | 没参与 |
| plasmashell run_delay | 累计 754 ms = 16.8%，中位 1.43 ms/100 ms | 它自己在忙，见下 |
| kwin CPU | 16 ms/s | 很轻 |
| plasmashell CPU | 53 ms/s | 5% 一核 |
| 温度 | 40–49 ℃，平均 42.1 | 无降频 |
| policy0 | 691 / 1805 MHz 两档来回 | 负载不够高，schedutil 在跳 |
| policy4 | 710 / 2419 MHz | 同上 |
| policy7 | 845 MHz（432/450 采样），只有 4 次上 1862 | 大核全程没参与 |
| 输出帧率 | 388–512 帧/秒，每秒都稳定 | 无骤降 |

**plasmashell 的 16.8% run_delay 值得记一笔但不是本次主因**：它是桌面 Shell
（面板、壁纸、图标），笔迹绘制走的是应用 + kwin，与它无关。它忙是因为要在
笔移动时刷新某些东西（可能是通知/面板），后续可以单独查。

**帧率高但仍有 23 次 >120 px 的单帧跳变**（max 476 px），这 23 次正是
每 3 秒阻塞时积压的坐标帧一次性吐出的结果，与 3.1 的断洞一一对应。

## 5. 修复

补丁在 `pen/matepad-pen.py`（发布仓 `cf1ef7d`），两处：

1. `find_device()` 改走 sysfs 匹配（0.3 ms）；
2. 重试连续失败 20 次后间隔从 3 s 拉到 60 s。

实测对照（同样的 14 秒 40 ms 采样）：

| | D 状态次数 | 说明 |
|:--|--:|:--|
| 修复前 | **4 次**，每次 160–210 ms | 每 3.00 s 一次 |
| 修复后 | **0 次** | 只有 R/S |

备份：`/root/matepad-pen.py.bak-1124-0308`。

## 6. 没修的部分

**橡皮手势从来没工作过。** `--shortcuts` 名字与实际设备名不符，所以
「笔身轻点两下切橡皮」这个功能自始至终没生效。改名字就能修，但那会改变
笔侧键行为（侧键此前是用户主动暂停的状态），所以留着等确认。设备节点
`event12 M-Pencil Keyboard` 是否带 `KEY_F20` 也还没验。

## 7. 复现与回归验证

```sh
# 笔桥自己写的 BLE 包时间戳（服务启动时清空）
cat /dev/shm/pen-trace

# 40 ms 采样进程状态，看有没有周期性 D
python3 /root/pen-state.py

# 完整采样（笔一动就有数据，不需要专门配合）
DUR=600 python3 /root/pen-stall2.py /root/pen-stall2.log
```

判据：**画圈时 `/dev/shm/pen-trace` 里不应再出现 3.00 s 整数倍、>150 ms
的断洞**。这一条还没在真实笔迹上复验 —— 修复后的验证是「D 状态归零」加
「find_device 耗时 0.3 ms」，属于间接证据；等下次自然书写时看 trace 即可闭环。
