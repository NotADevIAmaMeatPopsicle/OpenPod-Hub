<p align="center">
  <img src="docs/images/openpod-seed-pod.png" width="96" alt="OpenPod seed-pod icon">
</p>

# OpenPod Hub

The central guide and documentation portal for reclaiming retired **Mersive Solstice Pod Gen3 (`SP8096` / `APQ8096`)** hardware across **OpenPod Android** (Android 15 TV), **OpenPod Linux** (Mainline Linux `6.12` LTS), **OpenPod Conference**, and **OpenPod Patcher**.

**[Live Documentation Site](https://notadeviamameatpopsicle.github.io/OpenPod-Hub/)**

<p>
  <img src="https://img.shields.io/badge/Hardware-SP8096_%2F_MER--6641-2f6f55?style=flat" alt="Hardware SP8096" height="18">
  <img src="https://img.shields.io/badge/Android-15_%2F_LOS_22.2-2ea44f?style=flat" alt="Android 15" height="18">
  <img src="https://img.shields.io/badge/Linux-Mainline_6.12_LTS-2274c7?style=flat" alt="Mainline Linux 6.12" height="18">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat" alt="License Apache-2.0" height="18"></a>
</p>

**[Live Site](https://notadeviamameatpopsicle.github.io/OpenPod-Hub/)** · **[Start Here](docs/index.html)** · **[Hardware](docs/hardware.html)** · **[Android 15 TV](docs/android.html)** · **[Linux 6.12 & Cluster](docs/linux.html)** · **[Patcher & Conference](docs/tools.html)** · **[3D Enclosure](docs/enclosure.html)** · **[Safety & FAQ](docs/safety.html)**

## Ecosystem Repositories

| Repository | Purpose | Latest Tag / Status |
| :--- | :--- | :--- |
| **[OpenPod Patcher](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Patcher)** | Cross-platform Rust GUI flasher, keep-data upgrader, backup/restore tool, Android TV & Linux/Docker app picker | **[`v0.2.2`](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Patcher/releases/tag/v0.2.2)** |
| **[OpenPod Android](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Android)** | Source-buildable Android 15 (LineageOS 22.2) Native Android TV port (`device/mersive/sp8096/`, `0001-0037` patches, `OpenPodSettings`, native HDMI-CEC HAL, Dolby AC-3/E-AC-3 passthrough, `4K@60`) | **[`v0.2.0`](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Android/releases/tag/v0.2.0)** + `main` (Rev 4) |
| **[OpenPod Linux](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Linux)** | Mainline Linux `6.12.22` LTS kernel/DTS port, `TC358840` 1080p60 + `QUAT_MI2S` HDMI-IN capture, 5-Pod cluster, prebuilt Debian 12 images | **[`linux-v0.1.1`](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Linux/releases/tag/linux-v0.1.1)** |
| **[OpenPod Conference](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Conference)** | Self-contained Android TV (`io.openpod.tv`) wireless screen sharing, scan-and-join QR, Touchless Markup, scenic idle wallpapers, tabletop room controls, HDMI-IN, Dual-Display, signage, calendar, and Home Assistant MQTT APK | **[`v1.0.0`](https://github.com/NotADevIAmaMeatPopsicle/OpenPod-Conference/releases/tag/v1.0.0)** + `main` |

## Site Pages (`docs/`)

- `docs/index.html`: Start Here overview, use-case chooser cards, safe-start workflow, and repo links
- `docs/hardware.html`: `Inforce MER-6641` / `SP8096` teardown, PCB photos, `P9` UART / `SW1` continuity readings, eMMC & USB 3.0 storage notes
- `docs/android.html`: OpenPod Android (Android 15 TV) bring-up, tuned performance/stress test numbers, and media codec notes
- `docs/linux.html`: OpenPod Linux (Debian 12 stable baseline), live `TC358840` HDMI-IN pipeline, 5-Pod cluster showcase, and experimental CPU OPP / Ubuntu 26.04 tracks
- `docs/tools.html`: OpenPod Patcher walkthrough and OpenPod Conference Android TV wireless collaboration guide
- `docs/enclosure.html` & `docs/downloads/c64c-d2/`: Ruler-calibrated PCB & heatsink measurements plus SLA resin Variation D2 (1986 C64C wedge) STL files and parametric CAD generator
- `docs/safety.html`: Enclosure teardown, `VOL-` (`S3`) fastboot recovery, `persist`/`modem`/`bt_firmware` backup rules, and technical FAQ
