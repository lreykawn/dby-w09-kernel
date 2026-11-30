# Third-party components

Per-patch licence table. SPDX values below were read from the target file in
the Linux 7.2.10 tree, not assumed from the repository licence.

## Scope

Verified locally: the SPDX header of every target file listed, and the
byte-for-byte identity of `patches/0001`–`0015` against upstream.

Not verified: whether any target file's `Copyright` line covers contributions
made here. New files added by `0101`–`0103` are `GPL-2.0-only` by this project.

| Patch | Target file(s) | SPDX (verbatim) | Treatment |
|:--|:--|:--|:--|
| 0001 | `Documentation/devicetree/bindings/display/panel/novatek,nt36523.yaml` | `GPL-2.0-only OR BSD-2-Clause` | upstream, unchanged |
| 0002–0003 | `drivers/gpu/drm/panel/panel-novatek-nt36523.c` | `GPL-2.0-only` | upstream, unchanged |
| 0004 | `drivers/gpu/drm/msm/dsi/dsi_host.c` | `GPL-2.0-only` | upstream, unchanged |
| 0005 | `drivers/gpu/drm/msm/dsi/phy/dsi_phy_7nm.c` | `GPL-2.0` | upstream, unchanged |
| 0006 | `drivers/net/wireless/ath/ath11k/qmi.c` | `BSD-3-Clause-Clear` | upstream, unchanged |
| 0007 | `drivers/iio/adc/qcom-spmi-adc5.c` | `GPL-2.0` | upstream, unchanged |
| 0008, 0010 | `sound/soc/qcom/sm8250.c` | `GPL-2.0` | upstream, unchanged |
| 0009 | `sound/soc/qcom/qdsp6/q6afe{,.h,-dai}.c` | `GPL-2.0` | upstream, unchanged |
| 0011–0014 | `drivers/gpu/drm/panel/panel-novatek-nt36523.c` | `GPL-2.0-only` | upstream, unchanged |
| 0015 | `drivers/power/reset/reboot-mode.c` | `GPL-2.0-only` | upstream, unchanged |
| 0101 | `drivers/input/touchscreen/novatek-n9z*.c/.h` (new) | `GPL-2.0-only` | this project |
| 0101 | `.../bindings/input/touchscreen/novatek,n9z.yaml` (new) | `GPL-2.0-only OR BSD-2-Clause` | this project, dual as bindings require |
| 0101 | `drivers/input/touchscreen/{Kconfig,Makefile}` | `GPL-2.0-only` / `GPL-2.0` | this project |
| 0102 | `drivers/power/supply/dby-chg*.c/.h` (new) | `GPL-2.0-only` | this project |
| 0102 | `drivers/power/supply/dby-fg*.c/.h` (new) | `GPL-2.0-only` | this project |
| 0102 | `drivers/power/supply/mt5727.c` (new) | `GPL-2.0-only` | this project |
| 0102 | `drivers/power/supply/{Kconfig,Makefile}` | `GPL-2.0-only` / `GPL-2.0` | this project |
| 0103 | `drivers/video/backlight/rt8555_bl.c` (new) | `GPL-2.0-only` | this project |
| 0104 | `drivers/firmware/psci/psci.c` | `GPL-2.0-only` | this project |
| 0104 | `Documentation/devicetree/bindings/arm/psci.yaml` | `GPL-2.0` | this project |
| 0105 | `arch/arm64/Kconfig` | `GPL-2.0-only` | this project |
| 0106 | `sound/soc/codecs/lpass-tx-macro.c` | `GPL-2.0-only` | this project |
| 0106 | `sound/soc/qcom/qdsp6/q6{afe,afe-dai,asm-dai,routing}.c` | `GPL-2.0` | this project |
| 0106 | `sound/soc/qcom/sm8250.c` | `GPL-2.0` | this project, on top of 0008/0010 |
| 0107 | `drivers/media/i2c/{ov13b10,hi846}.c` | `GPL-2.0` | this project |
| 0108 | `drivers/media/platform/qcom/venus/{vdec,hfi_msgs}.c` | `GPL-2.0-only` | this project |
| 0109 | `drivers/pci/controller/dwc/pcie-qcom.c` | `GPL-2.0` | this project |
| 0110 | `drivers/rpmsg/Makefile` | `GPL-2.0` | this project |
| 0110 | `drivers/remoteproc/Kconfig` | `GPL-2.0-only` | this project |
| 0128 | `drivers/usb/typec/tcpm/qcom/qcom_pmic_typec{,_port}.c`, `qcom_pmic_typec_port.h` | `GPL-2.0` | upstream 0016–0021, unchanged |
| 0128 | `drivers/gpu/drm/msm/dsi/phy/dsi_phy_7nm.c`, `drivers/tty/serial/qcom_geni_serial.c`, `sound/soc/qcom/qdsp6/q6afe.c` | `GPL-2.0` | upstream 0016–0021, unchanged |
| 0128 | `drivers/gpu/drm/panel/panel-novatek-nt36523.c`, `sound/soc/codecs/lpass-{rx,tx,va}-macro.c` | `GPL-2.0-only` | upstream 0016–0021, unchanged |
| 0129–0130 | `drivers/input/touchscreen/novatek-n9z-afe.c` | `GPL-2.0-only` | this project |
| 0131 | `drivers/gpu/drm/panel/panel-novatek-nt36523.c` | `GPL-2.0-only` | this project |

`GPL-2.0` (no suffix) appears literally in several upstream files. It is kept
verbatim here rather than rewritten to `GPL-2.0-only`: the project is not
entitled to narrow someone else's grant. Where a file says `GPL-2.0`, treat it
as at least GPL-2.0 and read the file's own notice for the exact terms.

## Panel command tables

The four DDIC tables in `0131` ship with that patch and take the
`GPL-2.0-only` of the driver file they are compiled into. They were read from
the stock DTB on the units themselves (`/sys/firmware/fdt`), not from the
decompiled board snapshot.

## Data not distributed

Vendor firmware, the decompiled board snapshot and the memory include are not
in this repository and are not licensed by it. The extractor tools that
produce them do not grant rights to their input or output either.

## Licence texts

`LICENSE` holds GPL-2.0 in full. `BSD-3-Clause-Clear.txt` is copied verbatim
from Linux 7.2.10 `LICENSES/preferred/` for patch 0006, whose target file uses
that identifier — note it is *not* the same as `BSD-3-Clause` and that it
expressly grants no patent rights.
