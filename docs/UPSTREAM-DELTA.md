# Upstream delta

State as of 2026-12-01.

## 1. What our baseline actually is

`patches/0001`–`0015` were compared against
[`youzjuzi/dby-w09-kernel`](https://github.com/youzjuzi/dby-w09-kernel) `main`
file by file, using the GitHub Contents API blob SHA against a local
`git hash-object`. All fifteen matched exactly. No edits, no whitespace drift.

```
local 17 files (downloaded 2026-11-17) vs upstream 21 files (2026-11-23)
  identical names + identical content : 15   (0001-0015)
  same name, different content        :  0
  local only                          :  2   (0016-mt5727, 0017-dp-audio)
  upstream only                       :  6   (0016-0021, reassigned)
```

So the honest description of our baseline is: **upstream 0001–0015**, plus two
patches of our own that happened to occupy the next two numbers because
upstream had stopped at 0015 at the time.

> An earlier version of this repository's history attributed those two patches
> to upstream. That was wrong and was fixed before anything was published: the
> mt5727 patch contains `dby_chg`/`dby_fg` Makefile lines and the comment
> "我们用自己的 dby-fg 读电量", which is plainly local work.

## 2. Why our own patches start at 0101

Upstream now ships six patches in 0016–0021. If we also numbered ours from
0016, two different files would claim the same number in the same directory,
and anyone replaying `patches/*.patch` in shell-glob order would get a
sensible-looking but wrong tree. A separate hundred-block makes the boundary
visible at a glance and leaves room for 90 more local patches.

## 3. Upstream 0016–0021, merged as 0128

These six postdate our snapshot. All of them were adopted verbatim on
2026-11-30 and ship as a single patch, `0128`; each applied with fuzz 0.

| Upstream | Subject | What it changes here |
|:--|:--|:--|
| 0016 | `usb: typec: include VBUS IRQ in system wake set` | wake on cable detect, released again on resume |
| 0017 | `drm/msm/dsi: restore 7nm C-PHY DSICLK_SEL across PHY reset` | DT clock selection survives the PHY reset |
| 0018 | `drm/panel: nt36523: vsn bias settle` | VSN bias settle 2 ms → 12 ms before reset |
| 0019 | `tty: serial: qcom-geni: active-only suspend` | console port no longer holds the interconnect awake |
| 0020 | `ASoC: lpass-macro: runtime votes` | macro and dcodec votes move into runtime PM |
| 0021 | `ASoC: q6afe: lpass vote handle` | the vote client handle is stored and released |

0017 and 0018 touch the display path. Both fail as ESD or wrong-divider
symptoms rather than as a clean error, so prepare a rollback image before
booting a tree that includes them. Conflict surface with the local series was
`sound/soc/codecs/lpass-tx-macro.c` and `sound/soc/qcom/qdsp6/q6afe.c`,
different hunks in both cases.

## 4. Where the panel command tables come from

Upstream's `THIRD_PARTY.md` records that the decompiled board snapshot and the
panel command arrays were withdrawn from its tree.

The four DDIC tables carried by `0131` did not come from that snapshot. They
were read out of the stock DTB on the units themselves (`/sys/firmware/fdt`,
the four `lcd_kit_debussy_*_10p9_qcom` nodes), each with its full on and off
command list. `dby-w09-panel-data.h`, the single-variant header used by the
earlier approach, is no longer referenced by any source file.

## 5. Attribution

The Venus EOS threshold (0108) follows the conclusion svesnav published for
this board on 7.0. The change here was reimplemented against 7.2.10 rather
than copied; no files from that project are in this tree. Credit is in
`ACKNOWLEDGEMENTS.md`.
