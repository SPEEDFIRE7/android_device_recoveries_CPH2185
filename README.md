# TWRP 12.1 Device Tree — OPPO A15 / A15s (CPH2185 / OP4F2F / mt6765)

[![Telegram](https://img.shields.io/badge/Telegram-Join%20Channel-26A5E4?logo=telegram&logoColor=white)](https://t.me/OPPOA15Updates)

Telegram channel for CPH2185 and CPH2179 support.

Working **FBE v1 decryption** (verified on Android 16 GSI).

## Decryption Compatibility

- Data decryption has not been tested on stock ROM.
- The patched vendor provided for decryption is intended for GSI use only.

## Verified Decryption Fixes Included
- `ro.vendor.build.version.release=10`, `ro.vendor.build.security_patch=2021-06-05`, `ro.keymaster.xxx.*` matched to stock vendor.
- `mcDriverDaemon` loads **only** the 5 stock `trustonic.rc` `.drbin` drivers (`020f`, `0512`, `030b`, `030f`, `0907`).
  - Does **not** pre-load `0715` (`tdrv_rpmb`) or `0717` (`DrAndroid`), which caused `NO_FREE_INSTANCES (rc 0x27)` on `keymaster-4-0` and `rpmb_open`.
- `tee-1-0`, `teeregistry-1-0`, and `hal_cryptoeng_oppo` removed (not needed for decryption; `cryptoeng` hung holding a TEE slot).
- `keymaster-4-0` starts first alone; `gatekeeper-1-0` starts 3s later via `system/bin/cph2185-gk-delay.sh`.
- Dynamic partitions (`super`: `system`, `vendor`, `product`) and `fileencryption=aes-256-xts:aes-256-cts:v1`.

## Local Build
```bash
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync -j$(nproc --all) --force-sync --no-tags --no-clone-bundle
# place this tree at device/oppo/CPH2185
source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL="C"
lunch twrp_CPH2185-eng
mka adbd recoveryimage -j$(nproc --all)
```

## Patched vendor for decryption

[Download Vendor Patched for CPH2185](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/tag/vendor-patched). This patched vendor is intended for GSI use only; use it together with this recovery for decryption. Extract the ZIP before flashing the vendor image, or flash the downloaded IMG directly.

## Required flashing steps (GSI only)

**Important:** Before using this patched vendor for GSI decryption, flash the supplied `vbmeta_disabled.img` to all three partitions: `vbmeta`, `vbmeta_system`, and `vbmeta_vendor`. This patched vendor and procedure are intended for GSI use only. Data decryption has not been tested on stock ROM. Back up your data first.

Download the required images to the same folder as your platform-tools:

- [vbmeta_disabled.img](https://raw.githubusercontent.com/SPEEDFIRE7/android_device_recoveries_CPH2185/vendor_patched/vbmeta_disabled.img)
- [vendor-patched.img](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/download/vendor-patched/vendor-patched.img)
- [TWRP-CPH2185.img](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/download/twrp/TWRP-CPH2185.img)

Run these commands from your computer (replace filenames only if you renamed the downloaded files):

```bash
fastboot flash recovery TWRP-CPH2185.img
fastboot flash vbmeta vbmeta_disabled.img
fastboot flash vbmeta_system vbmeta_disabled.img
fastboot flash vbmeta_vendor vbmeta_disabled.img
fastboot reboot fastboot
fastboot flash vendor vendor-patched.img
fastboot reboot
```

The `fastboot reboot fastboot` command switches the device to **fastbootd**, which is needed to flash the dynamic `vendor` partition. Do not interrupt flashing. Use the recovery image matching the recovery you intend to install.
