# Vendor Patched for CPH2185

Patched vendor for the OPPO A15 (CPH2185), intended for use with GSI ROMs.

## Changelog

- Fixed IMEI display in the dialer using `*#06#` on GSI.
- Fixed fingerprint persistence after reboot. Up to three fingerprints can be enrolled.
- Fixed vibration on Android 16 (Android 10–15 are untested).

## Device compatibility

Fingerprint information is for CPH2185. The vendor may also work on CPH2179, but compatibility is not guaranteed.

## Known issues

No additional confirmed issues have been reported yet. Android 10–15 vibration and Play Integrity remain untested.

## Notes

- Use a compatible, specific custom recovery to decrypt the vendor. A generic recovery may not work.
- Back up your device-specific data before flashing. Do not flash device-specific identity or calibration partitions from another device.

## Recovery changelog

- Data decryption has not been tested on stock ROM.

## Recovery sources

- [TWRP 12.1](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/twrp_12.1)
- [OrangeFox 12.1](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/ofox_12.1)
- [PBRP 12.1](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/pbrp_12.1)
- [Recovery builder](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/recoveries_builder)

## Patched vendor download

[Vendor Patched release](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/tag/vendor-patched) — download the ZIP or IMG. Extract the ZIP before flashing the vendor image; an IMG can be flashed directly.

## Required GSI flashing procedure

**Important:** Flash `vbmeta_disabled.img` to all three partitions: `vbmeta`, `vbmeta_system`, and `vbmeta_vendor`. This patched vendor and its decryption setup are intended for GSI use only. Data decryption has not been tested on stock ROM. Back up your data before proceeding.

Download [vbmeta_disabled.img](https://raw.githubusercontent.com/SPEEDFIRE7/android_device_recoveries_CPH2185/vendor_patched/vbmeta_disabled.img), [vendor-patched.img](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/download/vendor-patched/vendor-patched.img), and the IMG for your chosen recovery from its release page.

From the folder containing the downloaded files, use the matching recovery filename:

```bash
fastboot flash recovery <recovery.img>
fastboot flash vbmeta vbmeta_disabled.img
fastboot flash vbmeta_system vbmeta_disabled.img
fastboot flash vbmeta_vendor vbmeta_disabled.img
fastboot reboot fastboot
fastboot flash vendor vendor-patched.img
fastboot reboot
```

Replace `<recovery.img>` with the exact downloaded filename (TWRP-CPH2185.img, OrangeFox-CPH2185.img, or PBRP-CPH2185.img). The reboot-to-fastboot command enters **fastbootd** for the dynamic `vendor` partition.
