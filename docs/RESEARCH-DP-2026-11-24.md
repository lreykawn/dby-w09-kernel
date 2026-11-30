# DP Alt Mode：照上游对齐，没有显示器能验到哪一步（2026-11-24）

**结论先行：软件侧已经全部就绪，而且比之前以为的更完整——`mdss_dp` 已经 bound、
DRM 连接器 `card1-DP-1` 已经注册、`hdmi-audio-codec.1.auto` 已经实例化。这一轮补上了
唯一还缺的一块（DP 音频 DAI link），并把 DP 图形里剩下那三条「成环就要黑屏」的边
单独装进一个默认关闭的文件里。**

**没法验证的部分诚实写在这里：没有 USB-C→HDMI 线、没有显示器，「插上去亮不亮」这一轮
仍然是未知。下面每一条都标了它属于「实测」还是「静态」。**

---

## 1. 实测到的（平板运行态，内核 #101）

```
journalctl -k:
  msm_dpu ae01000.display-controller: bound ae90000.displayport-controller (ops msm_dp_display_comp_ops)
/sys/class/drm:   card1-DP-1   card1-DSI-1   card1-Writeback-1
/sys/bus/platform/devices/ae90000.displayport-controller/:  driver, hdmi-audio-codec.1.auto,
  supplier:phy:phy-88e8000.phy.1, supplier:platform:88e8000.phy, supplier:platform:ae00000.display-subsystem
```

四件事一起成立，才说明这条链是通的：DP 控制器绑上了驱动、它拿到了 QMP PHY 的 DP cell
（`phy-88e8000.phy.1`）、它注册了 DRM 连接器、它还给 DP 音频注册了 hdmi-audio-codec。
这比 2026-11-23 那次的认知进了一步——那次只看到黑屏，以为 DP 整条都不可用。

`journalctl -k` 里当前 boot 的依赖环，涉及 DP 的只有这一对：

```
display-controller@ae01000: Fixed dependency cycle(s) with displayport-controller@ae90000
displayport-controller@ae90000: Fixed dependency cycle(s) with display-controller@ae01000
```

`fw_devlink` 丢掉环内的顺序保证，但两块都还是 probe 成了。**这不是问题**。

---

## 2. 和上游逐项对照（svesnav `usb/typec.dtsi` + 他的 DTS）

| 项 | 上游 | 我们 | 判断 |
|:--|:--|:--|:--|
| DP alt-mode svid / VDO | `0xff01` / `0x00001c46` | 同 | 一致（2 lane、HBR2、不反转） |
| redriver NB7VPQ904M | i2c15 `0x1c`，`vcc-supply` 1.8 V，`retimer-switch`+`orientation-switch`，port@0→SS、port@1→PHY，lanes 0-3 | 同 | 一致 |
| FSA4480 AUX 开关 | i2c15 `0x43`，1.8 V，`mode-switch`+`orientation-switch` | 同 | 一致 |
| connector ports | 0=HS 1=SS 2=SBU | 同 | 一致 |
| `mdss_dp_out` data-lanes | `<0 1>` | 同 | 一致 |
| `usb_1_qmpphy_dp_in` ↔ `mdss_dp_out` | 双向 endpoint | 同 | 一致 |
| QMP PHY 供电 | `vdda-phy=L9A(1.2V)`、`vdda-pll=L18A(0.92V)` | `vdda-phy=L18A(0.904V)`、`vdda-pll=L9A(1.2V)` | **不照抄**，见 §3.1 |
| DP 音频 dai-link | 有（mm3 + DisplayPort Playback） | **本轮补上** | 见 §4 |
| sink PDO | 只报 5 V 3 A | 5 V 2 A + 9 V 1.5 A | **保留**，见 §3.2 |

**结论：功能路径一字节不差。** 差异只有上面三行，两行是我方有意不同，一行是本轮补齐。

### 3. 两处「不照抄」的理由

**3.1 QMP PHY 的 supply 接反了。** 上游把 1.2 V 接到 `vdda-phy`、0.92 V 接到 `vdda-pll`，
而主线三块 SM8250 参考板（`sm8250-mtp` / `sm8250-hdk` / `sm8250-xiaomi-pipa`）全是
`vdda-phy = L18A(0.9 V)`、`vdda-pll = L9A(1.2 V)`。**三比一，而且三块都是官方参考板。**

他那边为什么没炸：这两路在这个板子上都是 `regulator-always-on` 固定电压，DT 里的
supply 引用只决定「谁持有引用」，不改变实际输出电压（L18A 恒 904 mV、L9A 恒 1200 mV）。
引用写反了，硬件电压是对的，只是命名不对。所以照抄他反而**错在自己这边**——不抄。

**3.2 sink PDO 多一条 9 V。** 上游只声明 5 V。我们多报 9 V / 1.5 A，是给 PD 源一个
协商上去的机会（#22 充电审计留下的口子）。声明能力不等于立刻索取，不改。

---

## 4. 这轮真正改的东西

### 4.1 补上 DP 音频（照上游的 sound 节点）

```dts
&sound {
    mm3-dai-link { link-name = "MultiMedia3";
        cpu { sound-dai = <&q6asmdai MSM_FRONTEND_DAI_MULTIMEDIA3>; }; };
    displayport-dai-link { link-name = "DisplayPort Playback";
        cpu { sound-dai = <&q6afedai DISPLAY_PORT_RX>; };
        platform { sound-dai = <&q6routing>; };
        codec { sound-dai = <&mdss_dp>; }; };
};
&q6asmdai { dai@2 { reg = <MSM_FRONTEND_DAI_MULTIMEDIA3>; }; };
```

两个坑，都是踩过的：

1. **顺序**。ASoC 按 `&q6asmdai` 子节点位置分配 PCM 号。MM3 必须排在 MM1/MM2 之后
   （`dai@2` 紧跟 `dai@1`），否则每个 PCM 都往后错一位，UCM profile 全废。
2. **codec 写法**。2026-11-23 那次写的是 7.0 的 `<&dp_display 0>`，7.2 的 `mdss_dp`
   上 `#sound-dai-cells = <0>`，多写一个 0 就解析失败——**一条 dai-link 解析失败会让整张
   snd-sm8250 probe 失败**，四喇叭和麦克风一起消失。现在写 `<&mdss_dp>`，并且
   `hdmi-audio-codec.1.auto` 已经在设备树里实例化了，这一层有硬件证据。

### 4.2 发现一处悬空：生产 DTB 里 DP 的 endpoint 比源码少三条——**本轮故意不补**

用 `dumpimage` 拆开卡上那份 FIT 的 DTB 反编译，和源码对照：

- 源码 `dby-w09-dp.dtsi` 里有 `&usb_1_qmpphy_dp_in { remote-endpoint = <&mdss_dp_out>; }`
  和 `&mdss_dp_out { remote-endpoint = <&usb_1_qmpphy_dp_in>; }`；
- **卡上那份 DTB 里没有这两条**，connector 的 SS/SBU 两个 endpoint 也没有。

也就是说：之前只把 `mdss_dp` 的 `status` 打开了，PHY ↔ DP 控制器这一段的 OF graph 是断的。

**但没有顺手补上。** 这两条一旦同时存在，就构成 phy ↔ mdss_dp 的双向 phandle 引用，
`fw_devlink` 会把它判成环、打印 `Fixed dependency cycle(s)`、丢掉环内的顺序边；
而 `mdss_dp` 是 `suppress_bind_attrs = true`，没有 bind 文件可以人工踢一脚，
于是它永远留在 deferred 队列里——它又是 msm 的一个 component，DRM master 绑不上、内屏黑，
系统却活着。2026-11-23 那次就是这么黑掉的（§31/§32 的记录 + `RESEARCH-DP-BLACKSCREEN`）。

所以这两条被搬到 **`dby-w09-dp-links.dtsi`**，`board.dts` 默认**不 include**。
理由写在那份文件的头注释里：`usb_1_qmpphy_out -> redriver_in` 那条同样成环，但它已经在
今天开机的 DTB 里跑了好几轮（phy 没有 `suppress_bind_attrs`，重新 probe 就回去了），风险等级不同。

**代价说清楚**：不 include 它，插上显示器时 AUX 可能通、主链路可能通（PHY 不靠 endpoint
拿资源），但 bridge 链是断的。等真有显示器，第一步就是把这一行 include 打开——那时
§6 的检查能在开机一分钟内告诉你会不会踩环。

顺带补上的只有 `i2c@884000` 的 `clock-frequency = <400000>`（源码有、旧 DTB 没有，无风险）。

---

## 5. 静态验证（能做的部分，做全）

```
cpp  exit 0；dtc exit 0；36 warnings（与历史 DTB 同量级，全是既有内容，没有新增）
节点级 diff（新 DTB vs 卡上生产 DTB，忽略 phandle 重编号）：
  只在生产：0 个
  只在新版：7 个 — dai@2、displayport-dai-link{cpu,platform,codec}、mm3-dai-link{cpu}
  属性集合变化：6 处
    mdss_dp            +phandle              （被 sound-dai 引用，必须）
    i2c@884000         +clock-frequency      （400 kHz）
    connector port@1/2 +remote-endpoint      （源码本来就有，旧 DTB 缺）
    fsa4480 endpoint   +phandle / redriver port@0 +phandle  （编号重排，无意义）
```

**没有节点消失、没有属性被删、没有 status 被改。** 功能面变化只有那 7 个节点和 i2c 速率。

DTB 文件 134315 B，sha256 `5a9b55eb…`；FIT sha256 `66b75040…`。

FIT 构成（这是最干净的实验设计）：

| 部件 | 卡上那份 | 新那份 | |
|:--|:--|:--|:--|
| kernel Image.gz | `b2de8618…` | 同 | 逐字节相同 |
| ramdisk | `ecff77d5…` | 同 | 逐字节相同 |
| DTB | `1fd0d819…` | `5a9b55eb…` | **唯一变化** |

---

## 6. 还是没验的，以及怎么验

**没验（没有硬件，无法验）**：插上 USB-C→HDMI 后能不能亮、分辨率/刷新率、HDMI 音频。

有显示器之后，**第一步先在 `board.dts` 末尾加一行 `#include "dby-w09-dp-links.dtsi"`**
（那是 PHY ↔ DP 的两条边，现在故意关着，见 §4.2），重编 DTB 装机；开机后确认内屏还亮、
`journalctl -k -b | grep -iE "aux_bridge|deferred probe pending"` 为空。然后：

```sh
# 1. 插上线之后先看协商
cat /sys/class/typec/port0-partner/supports_usb_power_delivery   # 与 DP 无关，但顺手
ls /sys/class/typec/port0-partner/                                # 应出现 port0-partner.0 (DisplayPort)
cat /sys/class/typec/port0/data_role                              # 应仍是 host

# 2. 再看 DRM 有没有识别到 sink
for c in /sys/class/drm/card1-DP-1/; do cat $c/status; cat $c/modes; done
#     status=connected 说明 AUX 通了（这一步过了，就说明 redriver/fsa4480 都对）

# 3. 最后看主链路
journalctl -k -b | grep -i "dp_link\|link training\|msm_dp"
```

`status=connected` 是分水岭：**AUX 通了就等于 Typec mux + FSA4480 + PHY 全对**，
剩下只是速率协商。如果 `status=disconnected` 而显示器是好的，问题在 alt-mode 协商，
不在我们的 DTS。

**风险点（唯一一个）**：`redriver`/`fsa4480` 带 `orientation-switch`，会注册 aux_bridge；
如果它拿不到 drm_bridge 就永久 deferred，那么开机的 regulator late-cleanup 会在 ~20 s 时
把 `panel-iovcc/vsp/vsn` 关掉 → **黑屏但系统活着**（2026-11-23 就是这样）。
本轮改动不碰这两个节点，但任何 DTB 变更后都要检查一次：

```sh
journalctl -k -b | grep -iE "aux_bridge|deferred probe pending"
```

空的就是安全的。

---

## 7. 回滚

卡上旧 FIT 在 `/dby-w09-kubuntu.itb.bak-1124-0138`（sha256 `788b5c46…`，即当前在跑那份）。
起不来的救援路径见 `RESEARCH-DP-BLACKSCREEN-2026-11-23.md` §7（鸿蒙里 rw 挂 SD 换 itb）。
