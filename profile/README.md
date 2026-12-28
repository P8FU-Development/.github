# Custom ROMs for POCO F8 Ultra (myron)

Maintainer: [@xt0032rus](https://github.com/xt0032rus)

Unofficial [Project Infinity-X](https://github.com/P8FU-Development/myron_ota) builds and device support for Xiaomi `myron`.

## Current work

- Android 17 device support and kernel maintenance
- Audio integration: MiSound, Dolby Atmos and ViPER4Android
- Display, touch and thermal behavior
- Build and OTA tooling

## Working

- ✅ Booting
- ✅ Touch
- ✅ HDR
- ✅ Dolby Vision
- ✅ Wi-Fi and hotspot
- ✅ Calls
- ✅ RIL (IMS)
- ✅ eSIM
- ✅ Battery
- ✅ Camera
- ✅ Bluetooth
- ✅ Audio
- ✅ Bose 2.1 surround (MiSound)
- ✅ Microphone
- ✅ Auto brightness (needs calibration)
- ✅ Sensors
- ✅ IR blaster
- ✅ Vibration
- ✅ NFC
- ✅ USB tethering
- ✅ Flashlight and brightness levels
- ✅ SELinux Enforcing
- ✅ UDFPS
- ✅ Double Tap to Wake
- ✅ Encryption
- ✅ ViPER4Android
- ✅ Root access (KernelSU-Next)

## Features added to the device trees

- 🎚️ Audio engine selector for Dolby Atmos, ViPER4Android or combined processing
- 🔊 Bose 2.1 scenario integration with MiSound
- 🖥️ D2 display controls, including per-app profiles, GEX AI SR model assets and 3D LUT options
- 🌡️ Automatic and per-app thermal scenes, plus a configurable charging-temperature limit
- 👆 High touch-sampling option with touch report-rate recovery
- 🎧 LDAC preference for compatible Bluetooth audio devices
- 🎙️ Stock three-microphone noise-reduction calibration and audio tuning

## Documentation

- [Installation instructions](https://github.com/P8FU-Development/myron_ota/blob/main/INSTALLATION.md)
- [Build instructions](INSTRUCTIONS.md)
- [Change history — English](https://github.com/P8FU-Development/android_device_xiaomi_myron/blob/inf/CHANGELOG.md)
- [История изменений — русский](https://github.com/P8FU-Development/android_device_xiaomi_myron/blob/inf/CHANGELOG.ru.md)

## Known issues

- ⚠️ Intermittent phantom touches
- ⚠️ Audio may crackle when switching MiSound, Dolby Atmos and ViPER4Android
- ⚠️ Face unlock is not available in the currently installed build

## Device status

Builds are unofficial. The feature list above describes changes present in the device trees; availability depends on the installed build. Known issues are listed separately.

## Repositories

### Device trees

- [Device tree — myron](https://github.com/P8FU-Development/android_device_xiaomi_myron)
- [Device tree — sm8850 common](https://github.com/P8FU-Development/android_device_xiaomi_sm8850-common)
- [MIUI camera device tree — myron](https://github.com/P8FU-Development/android_device_xiaomi_myron-miuicamera)

### Kernel

- [Kernel — sm8850](https://github.com/P8FU-Development/android_kernel_xiaomi_sm8850)
- [Kernel modules — sm8850](https://github.com/P8FU-Development/android_kernel_xiaomi_sm8850-modules)
- [Kernel device trees — sm8850](https://github.com/P8FU-Development/android_kernel_xiaomi_sm8850-devicetrees)
- [Kernel platform — common 6.12](https://github.com/P8FU-Development/kernel_platform_kernel-6.12_common)
- [Prebuilt kernel for myron](https://github.com/P8FU-Development/android_kernel_xiaomi_myron-prebuilt)
- [6.18 vendor boot adaptation](https://github.com/P8FU-Development/myron-6.18-vendor-boot-adaptation)
- [TWRP device tree — myron](https://github.com/P8FU-Development/TWRP_android_device_xiaomi_myron)

### Hardware

- [Xiaomi hardware](https://github.com/P8FU-Development/android_hardware_xiaomi)
- [Frameworks base](https://github.com/P8FU-Development/frameworks_base)
- [Qualcomm vendor SELinux policy](https://github.com/P8FU-Development/android_device_qcom_sepolicy_vndr)

### Vendor and Dolby

- [Vendor — myron](https://github.com/P8FU-Development/proprietary_vendor_xiaomi_myron)
- [Vendor — sm8850 common](https://github.com/P8FU-Development/proprietary_vendor_xiaomi_sm8850-common)
- [Vendor — MIUI camera for myron](https://github.com/P8FU-Development/proprietary_vendor_xiaomi_myron-miuicamera)
- [Dolby Atmos vendor](https://github.com/P8FU-Development/vendor_lunaris_dolby)
- [Dolby Atmos app](https://github.com/xt0032rus/packages_apps_DolbyAtmos)

### OTA

- [OTA metadata and releases](https://github.com/P8FU-Development/myron_ota)
