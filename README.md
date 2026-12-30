# OrangeFox Recovery 12.1 Device Tree — OPPO A15 / A15s (CPH2185 / OP4F2F / mt6765)

Device tree for OrangeFox Recovery on OPPO A15 / A15s.

## Decryption Configuration

The following fixes are documented in the companion TWRP and PBRP trees; OrangeFox compatibility must be verified separately.

- `ro.vendor.build.version.release=10`, `ro.vendor.build.security_patch=2021-06-05`, `ro.keymaster.xxx.*` matched to stock vendor.
- `mcDriverDaemon` loads **only** the 5 stock `trustonic.rc` `.drbin` drivers (`020f`, `0512`, `030b`, `030f`, `0907`).
  - Does **not** pre-load `0715` (`tdrv_rpmb`) or `0717` (`DrAndroid`), which caused `NO_FREE_INSTANCES (rc 0x27)` on `keymaster-4-0` and `rpmb_open`.
- `tee-1-0`, `teeregistry-1-0`, and `hal_cryptoeng_oppo` removed (not needed for decryption; `cryptoeng` hung holding a TEE slot).
- `keymaster-4-0` starts first alone; `gatekeeper-1-0` starts 3s later via `system/bin/cph2185-gk-delay.sh`.
- Dynamic partitions (`super`: `system`, `vendor`, `product`) and `fileencryption=aes-256-xts:aes-256-cts:v1`.

## Local Build

Use the OrangeFox 12.1 build environment and place this tree at `device/oppo/CPH2185` before building the recovery image.

## Device

![OPPO A15](https://github.com/melekpro/android_recovery_oppo_CPH2185/assets/23151934/fe7de2b7-fb9d-40e9-8ef7-599a2c9214b8)
