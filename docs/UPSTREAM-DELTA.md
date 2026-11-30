# Upstream delta

State as of 2026-11-23.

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

## 3. What upstream has that we do not

These six exist upstream and are **not** in our tree yet. They are not
rejections — they postdate our snapshot and have not been evaluated on this
unit.

| Upstream | Subject | Relevance here |
|:--|:--|:--|
| 0016 | `usb: typec: include VBUS IRQ in system wake set` | matters for wake-on-cable-detect; we have not tested |
| 0017 | `drm/msm/dsi: restore 7nm C-PHY DSICLK_SEL across PHY reset` | **likely relevant** — our panel is D-PHY, but the PHY reset path is shared |
| 0018 | `drm/panel: nt36523: vsn bias settle` | **likely relevant** — same panel driver we use; may affect wake-from-sleep |
| 0019 | `tty: serial: qcom-geni: active-only suspend` | console suspend behaviour |
| 0020 | `ASoC: lpass-macro: runtime votes` | **possibly relevant** — we touch the same TX macro for the 4-mic capture |
| 0021 | `ASoC: q6afe: lpass vote handle` | same area as above |

Recommended next step is to rebase onto upstream `main` and re-test 0017,
0018, 0020 and 0021 first, since they overlap code we already modified. The
rest of our patches do not touch those files, so the rebase should be
conflict-free outside `sound/soc/codecs/lpass-tx-macro.c`,
`sound/soc/qcom/qdsp6/q6afe*.c` and `drivers/gpu/drm/panel/panel-novatek-nt36523.c`.

## 4. What upstream deliberately removed

Upstream's `THIRD_PARTY.md` records that the decompiled board snapshot and the
panel command arrays were withdrawn from its tree. We follow the same rule:
`dby-w09-panel-data.h` is generated locally and is git-excluded.

## 5. Attribution

The Venus EOS threshold (0108) follows the conclusion svesnav published for
this board on 7.0. The change here was reimplemented against 7.2.10 rather
than copied; no files from that project are in this tree. Credit is in
`ACKNOWLEDGEMENTS.md`.
