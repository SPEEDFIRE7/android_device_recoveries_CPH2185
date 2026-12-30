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

[Vendor Patched release](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/releases/tag/vendor-patched) — download the ZIP or IMG. Extract the ZIP before flashing the vendor image with fastboot; an IMG can be flashed directly with fastboot. Use one of the three compatible recoveries above for decryption.
