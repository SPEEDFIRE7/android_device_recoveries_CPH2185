# OrangeFox 12.1 Device Tree — OPPO A15 / A15s (CPH2185 / OP4F2F / mt6765)

Working **FBE v1 decryption** (verified live on Android 16 GSI + stock Android 10 vendor).

## Verified Decryption Fixes Included
- `ro.vendor.build.version.release=10`, `ro.vendor.build.security_patch=2021-06-05`, `ro.keymaster.xxx.*` matched to stock vendor.
- `mcDriverDaemon` loads **only** the 5 stock `trustonic.rc` `.drbin` drivers (`020f`, `0512`, `030b`, `030f`, `0907`).
  - Does **not** pre-load `0715` (`tdrv_rpmb`) or `0717` (`DrAndroid`), which caused `NO_FREE_INSTANCES (rc 0x27)` on `keymaster-4-0` and `rpmb_open`.
- `tee-1-0`, `teeregistry-1-0`, and `hal_cryptoeng_oppo` removed (not needed for decryption; `cryptoeng` hung holding a TEE slot).
- `keymaster-4-0` starts first alone; `gatekeeper-1-0` starts 3s later via `system/bin/cph2185-gk-delay.sh`.
- Dynamic partitions (`super`: `system`, `vendor`, `product`) and `fileencryption=aes-256-xts:aes-256-cts:v1`.

> Optional note for OrangeFox cosmetic UI prop display: upstream `/sbin/foxstart.sh` checks `ro.vendor.build.version.release` before `ro.build.version.release`, so on GSI builds it can display Android 10 instead of 16 after boot. This does **not** affect decryption (which completes before `foxstart.sh` runs).

## Patched vendor for decryption

[Download Vendor Patched for CPH2185](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/tag/vendor-patched). Use this vendor together with this recovery for decryption. Extract the ZIP before flashing the vendor image with fastboot, or flash the downloaded IMG directly. Back up device-specific data first.

## OrangeFox recovery changelog

- Fixed data decryption.
- Added super partition support (System, Vendor and Product).
- System, Vendor and Product can be flashed from inside the recovery.
- Fixed flashlight.
