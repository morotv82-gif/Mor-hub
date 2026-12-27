# Winlator Mali (Bionic Edition) — Mor-hub Mirror

This repository contains a source mirror of **Winlator Mali (Bionic Edition) 1.2.1**, preserved for reference, building, and personal development.

> **Mirror notice:** This is an independent mirror maintained under `morotv82-gif/Mor-hub`. It is not the official upstream repository and is not affiliated with or endorsed by the upstream maintainers. Original authorship, ownership, and licenses remain with their respective holders.

- **Upstream:** https://github.com/GunaCharanTeja/WinlatorMali
- **Mirrored branch:** `bionic-mali-1.2`
- **Release:** 1.2.1 Bionic
- **Upstream status:** 1.2.1 is the final Winlator Mali release. Development continued in [Orion](https://github.com/GunaCharanTeja/Orion).

## About

Winlator Mali runs Windows (x86 / x86_64) applications and games on Android. It targets Mali devices, including MediaTek Dimensity, Samsung Exynos, and Google Tensor, and also supports Qualcomm Adreno devices.

### Main features

- BCn texture emulation to ASTC / ETC2 with persistent disk caching.
- Native EGL renderer with FSR, SGSR, FXAA, and other post-processing effects.
- ZeroFG frame generation using Vulkan compute.
- Mali telemetry HUD for GPU, CPU, battery, and frame-time information.
- Touch controls, gyro, USB gamepads, rumble, and an in-game controls editor.
- Community configurations, SteamGridDB artwork, and a save manager.

## Release and source

This mirror follows the upstream `bionic-mali-1.2` source branch, corresponding to release 1.2.1 Bionic. See the [upstream Releases page](https://github.com/GunaCharanTeja/WinlatorMali/releases) for original release packages and history. The upstream [1.2.1 release notes](RELEASE_NOTES_1.2.1.md) are included here.

## Build from source

The upstream project specifies JDK 17, Android SDK 34, Build-Tools 35.0.0, NDK 29.0.14206865, and CMake 3.22.1 or newer.

```bash
git clone https://github.com/morotv82-gif/Mor-hub.git
cd Mor-hub
./gradlew assembleRelease
```

On Windows, use `gradlew.bat assembleRelease`. APK outputs are written under `app/build/outputs/apk/<flavor>/release/`; upstream documents the `standard`, `ludashi`, and `antutu` flavors.

## Credits

Original project credit belongs to the respective authors and maintainers:

- **Winlator Mali:** [GunaCharanTeja (Fcharan)](https://github.com/GunaCharanTeja)
- **Winlator & Gladio:** [Bruno (brunodev85)](https://github.com/brunodev85)
- **Bionic fork:** [Pipetto Cripto](https://github.com/Pipetto-crypto)
- **BCn Vulkan layer:** [leegao](https://github.com/leegao)
- **HUD & File Manager:** [StevenMXZ](https://github.com/StevenMXZ)
- **Controller fixes:** [vivsi1](https://github.com/Vivsi1)
- **Theme system & CI:** [Noysz](https://github.com/Noysz)
- **Community Configs idea:** [The412Banner](https://github.com/The412Banner)
- **Reference implementations:** [longjunyu2](https://github.com/longjunyu2)
- **ZeroFG:** [hy300leosquizz-ctrl](https://github.com/hy300leosquizz-ctrl/ZeroFG)
- **Touch controls styling:** inspired by [Madeira](https://github.com/willfaust/madeira)

## Licenses

Included components are distributed under their respective licenses, including Wine/Proton (LGPL v2.1+), Box64 (MIT), FEX-Emu (MIT), Mesa (MIT/LGPL), DXVK (zlib/libpng), VKD3D (LGPL v2.1), libadrenotools (GPL v3), ZeroFG (Apache 2.0 / BSD 3-Clause), Inter Font (SIL OFL 1.1), and AOSP (Apache 2.0). Refer to the included license files and notices for applicable terms.

The upstream [Winlator Mali repository](https://github.com/GunaCharanTeja/WinlatorMali) remains the authoritative source for project history and attribution.
