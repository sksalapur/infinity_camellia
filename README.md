# Project Infinity X 4.3 (Android 17) — Xiaomi Redmi Note 10 5G / Note 10T 5G / POCO M3 Pro 5G (`camellia`)

Manifest, OTA feed, and release hub for **Unofficial Project Infinity X 4.3** (Android 17) on MediaTek MT6833 (`camellia` / `camellian` / `camelliap` / `camellianp`), powered by the **`FLUX 6.6 v1.1`** kernel ([`flux-6.6-v1.1`](https://github.com/sksalapur/kernel_xiaomi_mt6833/releases/tag/flux-6.6-v1.1)).

> [!NOTE]
> **Status:** Initial bring-up & port in progress. Releases and OTA JSON feeds (`ota/gapps/camellia.json`, `ota/vanilla/camellia.json`) will be published here once the first build is hardware-tested on `M2103K19I`.

## Key Highlights
- **MIUI 14 Camera (`MiuiCamera`) + `Aperture`:** Full stock camera integration (`48 MP`, front, macro, portrait, `120 fps` `HSR_120`) alongside LineageOS `Aperture` (`ApertureOverlayCamellia`).
- **Prebuilt IR Blaster App (`MiRemote`):** Pre-installed for Android 17.
- **5G NR Standalone (SA) Support & SIM Hot-Swap:** `config_telephony5gStandalone=true` + `mtk_5g_sa` boot helper (`AT+E5GOPT=7`) + `config_hotswapCapable=true`.
- **Touchscreen Support in AOSP / Recovery:** Novatek `NT36672C`/`NT36672D` & FocalTech `FT8722` recovery touch (`5` bundled recovery touch firmwares in `FLUX 6.6 v1.1`) paired with the `minui` DRM connector/CRTC null-guard fix.
- **`FLUX 6.6 v1.1` Kernel (`6.6.30-Flux-v1.1-gfb59084c4438`):** Frozen kernel with AAL brightness fix, fixed `0–255` auto-brightness curve, `mtk_rndis` USB tethering, OTG host sleep USB fix (`host-suspend-disable;`), QC 2.0 `9 V` & `fast_charge` & bypass, `CHARGE_FULL=4.90 Ah`, deep `s2idle`, `schedutil`, `AdpfMtkBridge`, Mali `r49p1`, MGLRU + `lz4`/`zstd` ZRAM, `BBR`/`FQ`, and `fastbootd`.
- **Built-in OTA Updates (`com.infinity.updater`) & `0.6x` Animations:** Separate `gapps/` and `vanilla/` GitHub-hosted OTA JSON feeds, plus default `0.6x` animation scales on first boot.

## Supported Devices (Unified)
`M2103K19C` (`camellia`), `M2103K19I` (`camellia`), `M2103K19G` (`camellian`), `M2103K19PI` (`camelliap`), `M2103K19PG` (`camellianp`).

## Credits
- **[Project Infinity X](https://github.com/ProjectInfinity-X)**, **[LineageOS](https://github.com/LineageOS)**
- **[SantiPT007](https://github.com/SantiPT007)**, **[_aLpHa](https://github.com/aLpHa-Git-69/kernel_xiaomi_mt6833_66)**, **[tiann & KernelSU](https://github.com/tiann/KernelSU)**, **[osm0sis](https://github.com/osm0sis)**
- **[cristidclxvi](https://github.com/cristidclxvi)**, **[dm700-devs](https://github.com/dm700-devs/device_xiaomi_camellia)**, **[fieldmar](https://github.com/fieldmar)**, **[Clément Songis](https://github.com/clement-songis)**, **[Sushrut1101](https://github.com/Sushrut1101)**, **[kasowskipawel-hub](https://github.com/kasowskipawel-hub)**, **[Aryan Sinha (`techyminati`)](https://github.com/techyminati)**, MediaTek, and Xiaomi / MiCode.
