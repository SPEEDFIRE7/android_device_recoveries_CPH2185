# PitchBlack Recovery (PBRP 12.1) Device Tree — OPPO A15 / A15s (CPH2185 / OP4F2F / mt6765)

Working **FBE v1 decryption** (verified live on Android 16 GSI + stock Android 10 vendor).

## Verified Decryption Fixes Included
- `ro.vendor.build.version.release=10`, `ro.vendor.build.security_patch=2021-06-05`, `ro.keymaster.xxx.*` matched to stock vendor.
- `mcDriverDaemon` loads **only** the 5 stock `trustonic.rc` `.drbin` drivers (`020f`, `0512`, `030b`, `030f`, `0907`).
  - Does **not** pre-load `0715` (`tdrv_rpmb`) or `0717` (`DrAndroid`), which caused `NO_FREE_INSTANCES (rc 0x27)` on `keymaster-4-0` and `rpmb_open`.
- `tee-1-0`, `teeregistry-1-0`, and `hal_cryptoeng_oppo` removed (not needed for decryption; `cryptoeng` hung holding a TEE slot).
- `keymaster-4-0` starts first alone; `gatekeeper-1-0` starts 3s later via `system/bin/cph2185-gk-delay.sh`.
- Dynamic partitions (`super`: `system`, `vendor`, `product`) and `fileencryption=aes-256-xts:aes-256-cts:v1`.

## Build via GitHub Actions
1. Push this tree to a GitHub repo (branch `android-12.1`).
2. Run **Actions → PBRP 12.1 Build (CPH2185)**.
3. Download artifact `PBRP-CPH2185-recovery` (`PBRP*.zip` and `recovery.img`).

## Local Build
```bash
repo init --depth=1 -u https://github.com/PitchBlackRecoveryProject/manifest_pb.git -b android-12.1
repo sync -j$(nproc --all) --force-sync --no-tags --no-clone-bundle
# place this tree at device/oppo/CPH2185
source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL="C"
lunch twrp_CPH2185-eng
mka pbrp -j$(nproc --all)
```
