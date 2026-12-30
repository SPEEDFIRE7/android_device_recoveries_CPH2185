# Vendor Patched for CPH2185

Patched vendor for the OPPO A15 (CPH2185), intended for use with GSI ROMs.

## Changelog

- Fixed IMEI display in the dialer using `*#06#` on GSI.
- Fixed fingerprint persistence after reboot. Up to three fingerprints can be enrolled.
- Fixed vibration on Android 16 (Android 10–15 are untested).
- Fixed Play Integrity (tested on a microG GSI only; other configurations are untested).

## Device compatibility

Fingerprint information is for CPH2185. The vendor may also work on CPH2179, but compatibility is not guaranteed.

## Known issues

No additional confirmed issues have been reported yet. Android 10–15 vibration and Play Integrity outside the tested microG GSI remain unverified.

## Notes

- Use a compatible, specific custom recovery to decrypt the vendor. A generic recovery may not work.
- Back up your device-specific data before flashing. Do not flash device-specific identity or calibration partitions from another device.

## Recovery sources

- [TWRP 12.1](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/twrp_12.1)
- [OrangeFox 12.1](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/ofox_12.1)
- [PBRP 12.1](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/pbrp_12.1)
- [Recovery builder](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/recoveries_builder)
