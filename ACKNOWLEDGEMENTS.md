# Acknowledgements

This project builds on the work of others. Where an idea came from is recorded
here; the code in this tree is our own unless a file says otherwise.

- **youzjuzi** ([dby-w09-kernel](https://github.com/youzjuzi/dby-w09-kernel),
  [dby-w09-linux](https://github.com/youzjuzi/dby-w09-linux)).
  Patches `0001`–`0015` are their work and the baseline this tree was developed on;
  the U-Boot recovery boot chain and the board DTS builder come from their
  repositories too. See the fork notice in the [README](README.md) and the
  per-patch licence table in [THIRD_PARTY.md](THIRD_PARTY.md).

- **CoWave-Fall**
  ([linux-on-arm-matepad11](https://github.com/CoWave-Fall/linux-on-arm-matepad11)).
  An independent mainline port for the same tablet. Their status page recorded
  that the folio keyboard's HOGP problem is a BlueZ CCC-read issue, and that RTC
  alarm wake works through the PMIC SDAM offset. The vibrator idea also came
  from them. No code was copied; the two projects are independent.

- **svesnav** ([linux-dby-w09](https://github.com/svesnav/linux-dby-w09),
  [kubuntu-dby-w09](https://github.com/svesnav/kubuntu-dby-w09)). Published a
  working DP Alt Mode device tree and the observation that the Venus EOS
  null-buffer address depends on the firmware revision. We followed those
  conclusions; the code here was written independently.

- **The Linux kernel community**: SM8250 platform support, the msm DRM driver,
  the Novatek NT36523 panel driver, ath11k and the Venus decoder. None of this
  exists without those.

- **Huawei**, for publishing an open-source kernel package for this device. It is
  a hardware reference only.

- Everyone who documented a Qualcomm PMIC quirk somewhere on the internet that
  turned out to be exactly the answer.
