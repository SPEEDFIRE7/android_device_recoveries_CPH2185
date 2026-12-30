# OrangeFox 12.1 Device Tree — OPPO A15 / A15s

**Device:** OPPO A15 / A15s  
**Device tree target:** CPH2185 / OP4F2F  
**Platform:** MediaTek MT6765

## Project status

This repository contains the OrangeFox 12.1 device tree for the OPPO A15 family.

> **Decryption status: not yet runtime-verified.** Build success alone does not prove that encrypted `/data` can be decrypted. Confirm decryption on the device and inspect recovery logs before describing FBE decryption as working.

## Decryption-related components

The updated source archive prepared for this device includes changes related to the Trustonic/Keymaster startup path, including:

- A dedicated `cph2185-gk-delay.sh` script for delayed Gatekeeper startup.
- Keymaster 4.0 Trustonic service and `mcDriverDaemon` components.
- Updated VINTF and SELinux service-context files.
- FBE v1 `fileencryption` configuration and dynamic-partition entries.

These files are configuration and integration components; their presence does not by itself establish successful decryption. Runtime validation is still required.

## Partitions and encryption

The device uses dynamic partitions hosted by `super`, including `system`, `vendor`, and `product`.

The data fstab entry is configured for FBE v1 using:

```
fileencryption=aes-256-xts:aes-256-cts:v1
```

Always compare the recovery fstab and crypto configuration against the exact stock firmware installed on the device.

## Build

Use an OrangeFox 12.1-compatible build environment and the CPH2185 device target. The build workflow and its required repository permissions must be configured in GitHub Actions before running it.

## Source replacement note

The source replacement workflow run on 2026-12-30 downloaded and validated the supplied archive, but GitHub rejected the push because the archive contained `.github/workflows/Ofox.yml` and the workflow token did not have the required `workflows` permission. Therefore, that run did **not** update this branch. Remove or separately handle workflow files in the source archive, or grant the required permission, before retrying the replacement.

## Safety

- Do not flash images built for a different device.
- Verify the recovery image and its partition target before flashing.
- Keep a copy of the stock firmware and a known-good recovery/restore path.
- Do not change partition layouts, boot images, kernel, DTB, or DTBO as part of a documentation or source-sync operation.
