# Project Infinity X 17 for Xiaomi Redmi Note 10 5G / Redmi Note 10T 5G / POCO M3 Pro 5G (`camellia`)

Manifest repository, build guide, platform patches, OTA hub, and device-specific change ledger for **Unofficial Project Infinity X 4.3** (Android 17 / `CP2A.260605.016`) on MediaTek MT6833 (`camellia` / `camellian` / `camelliap` / `camellianp`), built on top of [cristidclxvi](https://github.com/cristidclxvi)'s LineageOS 24.0 trees and [Project Infinity X](https://github.com/ProjectInfinity-X).

**Release:** [v4.3-20261224](https://github.com/sksalapur/infinity_camellia/releases/tag/v4.3-20261224) *(GApps & Vanilla)* · **Kernel Release:** [flux-6.6-v1.2](https://github.com/sksalapur/kernel_xiaomi_mt6833/releases/tag/flux-6.6-v1.2) · **Support:** [Telegram (`@camellia_builds_by_sks`)](https://t.me/camellia_builds_by_sks)  
**Builds:** `Project_Infinity-X-4.3-camellia-24.12.2026-GAPPS-UNOFFICIAL` · `Project_Infinity-X-4.3-camellia-24.12.2026-VANILLA-UNOFFICIAL`  
**Build date:** 24 December 2026 · **Build ID:** `CP2A.260605.016`  
**Kernel:** **`FLUX v1.2` `6.6.30-Flux-v1.2-g0dabf60efb58`** *(optional root zip: `6.6.30-Flux-KSU-v1.2-g0dabf60efb58-dirty`)*

[![Download GApps ROM on SourceForge](https://img.shields.io/badge/Download_GApps_ROM-SourceForge_2.15_GB-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white)](https://sourceforge.net/projects/camellia-custom-roms/files/InfinityX/GApps/Project_Infinity-X-4.3-camellia-24.12.2026-GAPPS-UNOFFICIAL.zip/download)
[![Download Vanilla ROM on SourceForge](https://img.shields.io/badge/Download_Vanilla_ROM-SourceForge_1.34_GiB-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white)](https://sourceforge.net/projects/camellia-custom-roms/files/InfinityX/Vanilla/Project_Infinity-X-4.3-camellia-24.12.2026-VANILLA-UNOFFICIAL.zip/download)
[![Telegram Support](https://img.shields.io/badge/Telegram_Support-Camellia_Lab-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/camellia_builds_by_sks)

> [!NOTE]
> **Initial `v4.3` GApps (`FLUX v1.2`) Release Highlights:** Built-in **OTA updates** (**Settings → System → Updates**, separate `gapps/` and `vanilla/` feeds), **fixed SD card initialization & Android `vold` mounting** (`cd-gpios = GPIO_ACTIVE_HIGH`, `sdcard-hlact = <0>`, `/devices/platform/11240000.mmc*`), **excluded fingerprint navigation keys** (`uinput-fpc`/`uinput-goodix`, fixes Power + Vol Down screenshots), **Bluetooth A2DP AAC VBR support**, **5 GHz DFS channel 100 refresh patch**, **dead WAP APN proxy removal** (`10.1.89.130:8000`), smoother **`0.5x` animations** by default, **fixed `0–255` auto-brightness curve**, **native Charging Control UI** (`LineageSDKOverlayCamellia`), fixed About Phone device props (`ro.infinity.{codename,soc,camera,fingerprint}`), and clean SELinux (`Enforcing`, `0` crashes).

---

## Key Highlights *(Included Since Initial Release)*

Core device features built into every release of this ROM:

- **MIUI 14 Camera (`MiuiCamera`) + `Aperture` Dual Support:** Full MIUI 14 Camera (`V14.0.6.0.TKSINXM` — 48 MP main, 8 MP front, macro, portrait, 120 fps slow-motion `HSR_120`) integrated right alongside LineageOS `Aperture` (with macro/auxiliary lenses unlocked via `ApertureOverlayCamellia`).
- **Prebuilt IR Blaster App (`MiRemote`):** Ships Xiaomi's `MiRemote` app out of the box (since Play Store marks older MIUI IR apps incompatible on Android 17).
- **5G NR Standalone (SA) Support & SIM Hot-Swap:** Enables `config_telephony5gStandalone=true` plus the `mtk_5g_sa` boot helper (`AT+E5GOPT=7`) so 5G NR SA attaches reliably at boot without manual `*#*#4636#*#*` toggles, alongside `config_hotswapCapable=true`.
- **Touchscreen Support in AOSP / Infinity X Recovery:** Enables touchscreen input inside recovery-as-boot across **`NT36672C`**, **`NT36672D`**, and **`FT8722`** panels (`c4f935356` on `FLUX` 6.6 with 5 bundled recovery touch firmwares; `c88153013f53` on legacy 4.14), paired with the `minui` DRM connector/CRTC null-guard fix (`a6933cc` / `patches/bootable_recovery/`).

---

## Why `FLUX` 6.6 Is a Huge Upgrade Over the Legacy 4.14 Kernel

This ROM ships **`FLUX` (Linux 6.6.30)** — tuned specifically for `camellia` with factory debug bloat stripped:

- **Smoother scrolling, app switching & Quick Settings:** Linux 6.6's **EEVDF** scheduler, faster `300 Hz` timer tick, **`schedutil`** default (MediaTek `cpufreq_sugov_ext.ko` bundled optional), live **`/dev/cpuctl` uclamp**, and our open-source **ADPF (`AdpfMtkBridge`)** boost the exact UI thread you're interacting with before frames drop — then relax when idle.
- **Much newer GPU driver (`Mali r32p1` → `r49p1`):** 17 releases newer ARM Mali Valhall graphics driver for better frame pacing, Vulkan support, and fewer stalls.
- **Better multitasking on 6 GB RAM:** **MGLRU** memory management plus **two-stage ZRAM compression** (`lz4` for speed + `zstd` to compress idle apps more tightly) holds more background apps open.
- **Snappier 5G & Wi-Fi:** **BBR** congestion control + **FQ** packet pacing (plus `CAKE` & native **WireGuard**) cut latency spikes and bufferbloat on mobile data and Wi-Fi.
- **Charging Control, `fastbootd`, security & storage:** Fixed `battery-manager` Charging Control (`charge_enabled` bypass + `fast_charge`), built-in **`fastbootd`** inside `boot.img`, active **`dvfsrc_req_ddr_opp`** DRAM bandwidth scaling, native **exFAT**, compressed **F2FS/EROFS**, **`io_uring`**, and modern ARM64 mitigations (**kCFI**, **BTI**, **PTR_AUTH**, **MTE**, **LSE atomics**).

### Verified On-Device Notes (`M2103K19I`)

- **Post-boot settling (`Project Infinity X 4.3 GApps`):** Immediately after clean-boot Setup Wizard & Play provisioning (`load avg 23.33`), `SystemUI` `gfxinfo` jank was `28.64%` (`p50=20ms`, `p95=73ms`); after settling ~20 min post-restore, jank dropped to **`12.93%`** (`p50=12ms`, `p90=22ms`, `p95=30ms`, `p99=57ms`, GPU `p50=5ms`). Allow 15–30 minutes after clean flash (plus an idle-charging cycle for ART `bg-dexopt-job`) for steady-state smoothness.
- **Runtime stability:** **`0` crashes**, **`0` ANRs**, **`0` `hal_fingerprint_default` AVCs**, **`0` `system_suspend` AVCs**, **`0` `LineageHealth` errors**, **`0` `dvfsrc_req_ddr_opp -1` errors**, SELinux **`Enforcing`**.
- **SD card & input fixes (`v1.2`):** `sm list-disks` detects `disk:179,0` (`SanDisk`, `255,869,321,216 B` via `/devices/platform/11240000.mmc*`); `dumpsys input` lists `ExcludedDeviceNames: [uinput-fpc, uinput-goodix]`; **Power + Vol Down** screenshot verified working.
- **Display & auto-brightness:** `1080x2400 @ 90.0 Hz` (`activeMode=2`), live rescaled `0–255` curve verified (`37.64 lux → 0.167`, `101 lux → 0.178`).
- **About Phone & defaults:** `ro.infinity.codename=camellia`, `ro.infinity.soc=MediaTek Dimensity 700 (MT6833)`, `ro.infinity.camera=48MP + 2MP + 2MP / 8MP`, `ro.infinity.fingerprint=Project_Infinity/4.3/camellia/24.12.2026`, `ro.build.type=user` / `release-keys`, all 3 animation scales defaulted to `0.5`.

---

## Supported Models

| Model | Market Name | SKU |
|---|---|---|
| M2103K19C | Redmi Note 10 5G (CN) | `camellia` |
| M2103K19I | Redmi Note 10T 5G (IN) | `camellia` |
| M2103K19G | Redmi Note 10 5G (Global) | `camellian` |
| M2103K19PI | POCO M3 Pro 5G (IN) | `camelliap` |
| M2103K19PG | POCO M3 Pro 5G (Global) | `camellianp` |

---

## Project Infinity X 4.3 Test Status

| Model | Device | SKU | Status on this release |
|---|---|---|---|
| M2103K19I | Redmi Note 10T 5G (India) | `camellia` | **Tested** |
| M2103K19C | Redmi Note 10 5G (China) | `camellia` | Unverified |
| M2103K19G | Redmi Note 10 5G (Global) | `camellian` | Unverified |
| M2103K19PI | POCO M3 Pro 5G (India) | `camelliap` | Unverified |
| M2103K19PG | POCO M3 Pro 5G (Global) | `camellianp` | Unverified |

Only `M2103K19I` has been tested on Project Infinity X 4.3.

### Hardware notes and known issues
- NFC hardware is absent on `camellia` (China/India) and `camelliap` (India); this is expected, not a ROM bug. Global `camellian` and `camellianp` have NFC hardware, but global NFC is untested on Android 17.
- GApps zip size is `2,153,704,457` bytes (`5.93 MiB` over GitHub Releases' `2 GiB` per-asset cap), so full ROM zips are hosted on **SourceForge** ([`InfinityX/GApps/`](https://sourceforge.net/projects/camellia-custom-roms/files/InfinityX/GApps/) and [`InfinityX/Vanilla/`](https://sourceforge.net/projects/camellia-custom-roms/files/InfinityX/Vanilla/)). Companion images (`boot.img`, `dtbo.img`, `vbmeta*.img`), `FLUX v1.2` AnyKernel3 zips, and checksums are attached directly to each GitHub Release.
- Vanilla zip size is `1,442,407,701` bytes (`1.34 GiB`), hosted on SourceForge `InfinityX/Vanilla/` with its own isolated `ota/vanilla/camellia.json` feed (`UpdaterOverlayCamelliaVanilla.apk` only — zero GApps).
- FM Radio is untested on Project Infinity X 4.3.
- 5G NR SA attach and camera/IR end-to-end user spot checks on Infinity X 4.3 are pending SIM insertion (hardware services & HALs verified registered cleanly).
- DT2W immediately after DT2S may not register; wait approximately 0.6 seconds after the screen turns off.

## What Works (Verified on `M2103K19I`)

- **Boot & Security:** Enforcing SELinux, Infinity X recovery-as-boot with MT6833 DRM guard & Novatek/FocalTech recovery touchscreen support
- **Location & Google Services:** Bundled Pixel GMS (`vendor/pixel/gms`), live Google `network` & `fused` location lock (`hAcc=20.48 m` indoor)
- **Connectivity & Telephony:** Wi-Fi 2.4/5 GHz (`5180 MHz`, `390 Mbps`, stale DFS ch100 refresh patch), Bluetooth (`persist.bluetooth.a2dp_aac.vbr_supported=true`), dead WAP APN proxy (`10.1.89.130:8000`) excluded, `mtk_5g_sa` helper (`/vendor/bin/mtk_5g_sa`), `mtk_rndis.gs4` USB tethering support, `config_hotswapCapable=true`
- **Cameras & IR:** `MiuiCamera.apk` + `Aperture.apk` (`ApertureOverlayCamellia`), `media.camera` (5 camera devices), `IConsumerIr` + prebuilt `MiRemote.apk`
- **Storage & Input (`v1.2`):** SD card initialization & `vold` mounting fixed (`cd-gpios = GPIO_ACTIVE_HIGH`, `sdcard-hlact = <0>`, `/devices/platform/11240000.mmc*`; `256 GB` SanDisk SDXC detected as `disk:179,0`), fingerprint navigation keys excluded (`uinput-fpc`, `uinput-goodix` — Power + Vol Down screenshots verified)
- **Hardware & Power:** `IFingerprint` (`0` FP AVCs), auto-brightness (fixed `0–255` curve), `90 Hz / 60 Hz` display, HBM / `ISunlightEnhancement`, native Charging Control UI (`charge_enabled=1` bypass, `0` `LineageHealth` errors) & `fast_charge=1` toggle, OTG host sleep USB fix (`host-suspend-disable;`), `CHARGE_FULL=4.88–4.90 Ah`
- **Kernel & Performance (`FLUX 6.6 v1.2`):** `6.6.30-Flux-v1.2-g0dabf60efb58` (`279` modules + `5` recovery touch firmwares, `HZ=300`, EEVDF, `schedutil` default / `cpufreq_sugov_ext.ko` optional, `BBR`/`FQ`, MGLRU `0x0001`, `lz4` + idle `zstd` multi-comp ZRAM, `AdpfMtkBridge` + `ADPF_DEFAULT`, `0` `dvfsrc_req_ddr_opp -1` errors, `fastbootd` inside `boot.img`, `CONFIG_KALLSYMS_ALL=y`)
- **Root Options:** Ships unrooted (**`FLUX-base`**). Patch `boot.img` with **Magisk / APatch**, **or** sideload **`FLUX-camellia-6.6-ksu-v1.2-AnyKernel3.zip`** + official **KernelSU Manager (`me.weishu.kernelsu` v3.3.2)**. *(Use the **AnyKernel3 zip** so Infinity X recovery stays intact! Do **not** patch `boot.img` using KernelSU/KSU-Next/ReSukiSU Manager apps.)*

---

## Repository Map

| Tree Path | Repository / Source | Branch / Patches |
|---|---|---|
| Release, Manifest & OTA Hub | [sksalapur/infinity_camellia](https://github.com/sksalapur/infinity_camellia) | `infinity-17` |
| `device/xiaomi/camellia` | [sksalapur/android_device_xiaomi_camellia](https://github.com/sksalapur/android_device_xiaomi_camellia) | `infinity-17` (`9405049`) — Infinity X 4.3 adaptation, `UpdaterOverlayCamellia{Gapps,Vanilla}`, `LineageSDKOverlayCamellia`, `0.5x` anim defaults, About Phone props, `0–255` brightness, FP `dontaudit`, `wakeup2`/`input0` `sysfs_wakeup`, `11240000.mmc*` fstab entry, `excluded-input-devices.xml`, `a2dp_aac.vbr_supported=true` |
| `hardware/lineage/interfaces` | [sksalapur/android_hardware_lineage_interfaces](https://github.com/sksalapur/android_hardware_lineage_interfaces) | `infinity-17` (`893ca4b`) — sysfs HBM enable value (`2`/`3`) + open-source `AdpfMtkBridge.h` |
| `device/xiaomi/miuicamera-camellia` | [sksalapur/android_device_xiaomi_miuicamera-camellia](https://github.com/sksalapur/android_device_xiaomi_miuicamera-camellia) | `voltage-17` (reused) |
| `kernel_camellia_6.6` *(prebuilt for `FLUX`)* | [sksalapur/kernel_xiaomi_mt6833](https://github.com/sksalapur/kernel_xiaomi_mt6833) | `camellia-6.6` (`flux-6.6-v1.2` @ `0dabf60ef`) |
| `kernel/xiaomi/camellia` *(legacy 4.14 fallback)* | [sksalapur/android_kernel_xiaomi_camellia](https://github.com/sksalapur/android_kernel_xiaomi_camellia) | `voltage-17` (reused) |
| `kernel/xiaomi/vendor` | [sksalapur/android_kernel_modules_xiaomi_camellia](https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia) | `voltage-17` (reused) |
| `vendor/mediatek/ims` | [sksalapur/android_vendor_mediatek_ims](https://github.com/sksalapur/android_vendor_mediatek_ims) | `voltage-17` (reused) |
| `device/mediatek/sepolicy_vndr` | [LineageOS/android_device_mediatek_sepolicy_vndr](https://github.com/LineageOS/android_device_mediatek_sepolicy_vndr) | `lineage-24.0` (unmodified upstream) |
| `hardware/mediatek` | [LineageOS/android_hardware_mediatek](https://github.com/LineageOS/android_hardware_mediatek) | `lineage-24.0` (unmodified upstream) |
| `hardware/xiaomi` | [LineageOS/android_hardware_xiaomi](https://github.com/LineageOS/android_hardware_xiaomi) | `lineage-24.0` (unmodified upstream) |
| `bootable/recovery` | [`patches/bootable_recovery/`](patches/bootable_recovery/) | `minui` null connector/CRTC guard & free |
| `frameworks/av` | [`patches/frameworks_av/`](patches/frameworks_av/) | MediaTek Codec2 `dequeueBuffer` release-fence FD leak fix |
| `hardware/interfaces` | [`patches/hardware_interfaces/`](patches/hardware_interfaces/) | Allow Xiaomi MultiHAL vendor sensor type `75` |
| `packages/apps/FMRadio` | [`patches/packages_apps_FMRadio/`](patches/packages_apps_FMRadio/) | Fix LP64 `RDSData_Struct` size mismatch |
| `packages/modules/Bluetooth` | [`patches/packages_modules_Bluetooth/`](patches/packages_modules_Bluetooth/) | MTK sniff-subrating guard, A2DP reconnect, stray HCI event filter (3 patches) |
| `packages/modules/Wifi` | [`patches/packages_modules_Wifi/`](patches/packages_modules_Wifi/) | MTK `configureChip` quirk, country-code fallback, SoftAP/STA channel sharing (3 patches) |
| `external/wpa_supplicant_8` | [`patches/external_wpa_supplicant_8/`](patches/external_wpa_supplicant_8/) | Refresh stale cached channel list after vendor country-code update (5 GHz DFS ch100 fix) |
| `vendor/apn` | [`patches/vendor_apn/`](patches/vendor_apn/) | Drop dead WAP proxy `10.1.89.130:8000` (`default,supl`) |

> **Private proprietary repositories:** `vendor/xiaomi/camellia` ([proprietary_vendor_xiaomi_camellia](https://github.com/sksalapur/proprietary_vendor_xiaomi_camellia)) and `vendor/xiaomi/miuicamera-camellia` ([proprietary_vendor_xiaomi_miuicamera-camellia](https://github.com/sksalapur/proprietary_vendor_xiaomi_miuicamera-camellia)) remain private. Their two entries are commented out in `local_manifests/camellia.xml`. Public builders must extract the required blobs from stock MIUI 14 Android 13 (`V14.0.x` / `V14.0.6.0`) firmware for the target SKU using `extract-files.py`.

---

## Build Instructions

1. **Initialize Project Infinity X 17:**
   ```bash
   mkdir infinity-17 && cd infinity-17
   repo init --depth=1 --no-repo-verify --git-lfs -u https://github.com/ProjectInfinity-X/manifest -b 17 -g default,-mips,-darwin,-notdefault
   ```
2. **Download the local manifest:**
   ```bash
   mkdir -p .repo/local_manifests
   curl -fsSL https://raw.githubusercontent.com/sksalapur/infinity_camellia/infinity-17/local_manifests/camellia.xml -o .repo/local_manifests/camellia.xml
   ```
3. **Prepare proprietary blobs & sync:**
   Leave the two private proprietary entries commented out for public builds (extract blobs from stock MIUI 14 `V14.0.x` / `V14.0.6.0` after sync via `./extract-files.py`). Synchronize with:
   ```bash
   repo sync -c --no-clone-bundle --no-tags -j$(nproc)
   ```
4. **Apply the 12 platform patches (from `infinity_camellia/patches/`):**
   ```bash
   git clone --depth=1 -b infinity-17 https://github.com/sksalapur/infinity_camellia.git /tmp/infinity_camellia
   for repo in bootable/recovery frameworks/av hardware/interfaces packages/apps/FMRadio packages/modules/Bluetooth packages/modules/Wifi external/wpa_supplicant_8 vendor/apn; do
     name="${repo//\//_}"
     git -C "$repo" am /tmp/infinity_camellia/patches/"$name"/*.patch
   done
   ```
5. **Stage `FLUX 6.6 v1.2` prebuilt** (`Image.gz`, `dtb/`, `firmware/`, `modules/`) into `device/xiaomi/camellia/prebuilt/flux-6.6/` (or build from [`sksalapur/kernel_xiaomi_mt6833`](https://github.com/sksalapur/kernel_xiaomi_mt6833) `flux-6.6-v1.2`).
6. **Build (GApps or Vanilla):**
   ```bash
   export WITH_GAPPS=true   # set false for Vanilla
   export SOONG_INCREMENTAL_ANALYSIS=false  # recommended on 16 GB RAM hosts
   source build/envsetup.sh
   lunch infinity_camellia-userdebug
   m bacon
   ```

---

## Flashing Project Infinity X 4.3 (Clean Flash Required from Other ROMs / MIUI)

Required firmware: stock MIUI 14 Android 13 (`V14.0.x` / `V14.0.6.0`). This device uses recovery-as-boot (`boot.img` contains Infinity X recovery). Use `gapps-*` or `vanilla-*` images matching your chosen variant:

```bash
# Replace <variant> with gapps or vanilla
fastboot flash dtbo <variant>-dtbo.img
fastboot flash vbmeta <variant>-vbmeta.img
fastboot flash vbmeta_system <variant>-vbmeta_system.img
fastboot flash vbmeta_vendor <variant>-vbmeta_vendor.img
fastboot flash boot <variant>-boot.img
fastboot reboot recovery
```

In Infinity X Recovery:
1. Select **Factory reset → Format data / factory reset** *(mandatory when coming from MIUI, VoltageOS, or any other ROM — different signatures/data format cause Gboard/Launcher crash loops)*.
2. Select **Apply update → Apply from ADB** and run:
   ```bash
   adb sideload Project_Infinity-X-4.3-camellia-24.12.2026-GAPPS-UNOFFICIAL.zip
   ```
3. Tap **Reboot system now** *(GApps is already bundled in the `GAPPS` build — do **not** sideload MindTheGapps separately!)*.

### Rooting (`FLUX-base` vs. `FLUX-KSU`)
- **Magisk / APatch:** Patch `boot.img` from this exact release (`CONFIG_KALLSYMS_ALL=y`) and flash via `fastboot flash boot <patched.img>`.
- **KernelSU (`FLUX-KSU`):** First boot into Project Infinity X 4.3 (`FLUX-base`), then reboot to Infinity X Recovery and sideload **`FLUX-camellia-6.6-ksu-v1.2-AnyKernel3.zip`** *(preserves Infinity X recovery!)*. Install **official KernelSU Manager (`me.weishu.kernelsu` v3.3.2)**.
- **Do NOT** patch `boot.img` with KernelSU / KernelSU-Next / ReSukiSU Manager apps (non-GKI `6.6.30-Flux` kernel).
- **Do NOT** flash older standalone VoltageOS-ramdisk `boot-camellia-6.6-flux-ksu-fastbootd.img` files if you want to keep Infinity X recovery.

> Keep the bootloader unlocked and **never relock it**. Verify downloaded files against `SHA256SUMS.txt`.

### Updates / OTA

**OTA updates are wired into `com.infinity.updater`** (**Settings → System → Updates**):
- **GApps feed:** [`ota/gapps/camellia.json`](https://raw.githubusercontent.com/sksalapur/infinity_camellia/infinity-17/ota/gapps/camellia.json) *(live — points to SourceForge `InfinityX/GApps/`)*
- **Vanilla feed:** [`ota/vanilla/camellia.json`](https://raw.githubusercontent.com/sksalapur/infinity_camellia/infinity-17/ota/vanilla/camellia.json) *(live — points to SourceForge `InfinityX/Vanilla/`)*
- **Changelog:** [`ota/changelog/camellia.txt`](https://raw.githubusercontent.com/sksalapur/infinity_camellia/infinity-17/ota/changelog/camellia.txt)

*(Note: OTAs replace `boot.img` with unrooted `FLUX-base`, so `FLUX-KSU` / Magisk / APatch users should re-flash their root zip/boot image after updating.)*

---

## GPLv2 Kernel Sources

- **`FLUX` 6.6 kernel source, branch `camellia-6.6`:** https://github.com/sksalapur/kernel_xiaomi_mt6833/tree/camellia-6.6
- **Exact `FLUX` 6.6 commit used for this release:** https://github.com/sksalapur/kernel_xiaomi_mt6833/commit/0dabf60efb58e2190214c414d8105d1800d70541
- **`FLUX` 6.6 GPL-2.0 license:** https://github.com/sksalapur/kernel_xiaomi_mt6833/blob/camellia-6.6/COPYING
- **Legacy 4.14 kernel source, branch `voltage-17`:** https://github.com/sksalapur/android_kernel_xiaomi_camellia/tree/voltage-17
- **Connectivity kernel modules (4.14):** https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia/tree/voltage-17

## Credits & Acknowledgments

- **[Project Infinity X](https://github.com/ProjectInfinity-X)** & **[LineageOS](https://github.com/LineageOS)** — ROM sources, recovery, Updater, and MediaTek/Xiaomi common HALs.
- **[SantiPT007](https://github.com/SantiPT007)** — Primary author of [`SantiPT007/kernel_xiaomi_mt6833`](https://github.com/SantiPT007/kernel_xiaomi_mt6833) (`camellia-6.6-r2.0`): MT6833 Linux 6.6 GKI bring-up, panel/touch/HBM/battery/audio/BPF fixes, and packaging scripts powering **`FLUX`**.
- **[_aLpHa](https://github.com/aLpHa-Git-69/kernel_xiaomi_mt6833_66)** — USB OTG deferral, `mt6360_pmu_chg` OTG boost, `AW87559` preset loader, and BPF fixes in `r2.0`.
- **[tiann & KernelSU contributors](https://github.com/tiann/KernelSU)** — Official upstream KernelSU (`v3.3.2`) powering the optional `FLUX-KSU` zip.
- **[osm0sis](https://github.com/osm0sis)** — [AnyKernel3](https://github.com/osm0sis/AnyKernel3) installer framework.
- **[cristidclxvi](https://github.com/cristidclxvi)** — LineageOS 23.2 & 24.0 base device tree, 4.14.357-openela kernel + Linux 5.10 BPF backport, MT6833 connectivity kernel modules, MediaTek IMS fork, platform patches, hardware notes, and upstream fixes (`excluded-input-devices.xml` for Power + Vol Down screenshots, Bluetooth A2DP AAC VBR support, and dead WAP APN proxy removal).
- **[Wmakes](https://github.com/Wmakes)** — `external/wpa_supplicant_8` stale channel-list refresh patch (5 GHz DFS channel 100 fix) and Linux 6.6 SD card compatibility report ([`SantiPT007/kernel_xiaomi_mt6833#1`](https://github.com/SantiPT007/kernel_xiaomi_mt6833/issues/1)).
- **[dm700-devs](https://github.com/dm700-devs/device_xiaomi_camellia)** — `rio004`, `bengris32`, `Zinadin Zidan`, `SahilSonar`, `Matsvei Niaverau`, `Jerry Zhang`, `Arne Coucheron`, and `Arian`.
- **[fieldmar](https://github.com/fieldmar)** — VoLTE IMS fix, `gold` Wi-Fi/BT firmware, Codec2 fence-leak patch, and Wi-Fi repeater hotspot.
- **[Clément Songis](https://github.com/clement-songis)** — Charging control, fast charge, zram writeback/lmkd tuning, A2DP reconnect fix, and `camellian` NFC testing.
- **[PawelKowalsky](https://github.com/PawelKowalsky)** — Bug report leading to the Bluetooth A2DP AAC VBR fix.
- **[Sushrut1101](https://github.com/Sushrut1101)** & **[kasowskipawel-hub](https://github.com/kasowskipawel-hub)** — Firmware selection & testing on POCO M3 Pro 5G.
- **[Aryan Sinha (techyminati)](https://github.com/techyminati)** — `android_vendor_mediatek_ims` unified MTK IMS package.
- **Xiaomi / MiCode (`camellian-t-oss`)** — Stock kernel sources, MIUI 14 `V14.0.6.0` blobs, `MiRemote`, and `MiuiCamera`.
