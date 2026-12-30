# OPPO A15 CPH2185 Recovery Builder

Independent GitHub Actions build workflows for **TWRP**, **OrangeFox**, and **PitchBlack Recovery Project (PBRP)**.

## Build runner

These workflows are configured for the repository's self-hosted runner:

- **Runner label:** `namespace-profile-speed`
- **Operating system:** Ubuntu 24.04 LTS
- **Workflow setting:** `runs-on: namespace-profile-speed`

The runner must be online and registered with the repository (or with the fork where the workflow is run), and it must have the `namespace-profile-speed` label. The runner account must also have permission to install the required packages with `sudo`.

## Device tree source branches

All three device-tree branches are hosted in this repository:

| Recovery | Source branch | Source link |
|---|---|---|
| TWRP | `twrp_12.1` | [Open TWRP source](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/twrp_12.1) |
| OrangeFox | `ofox_12.1` | [Open OrangeFox source](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/ofox_12.1) |
| PBRP | `pbrp_12.1` | [Open PBRP source](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185/tree/pbrp_12.1) |

## Upstream build manifests

- **TWRP 12.1:** [minimal-manifest-twrp/platform_manifest_twrp_aosp](https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp) — branch `twrp-12.1`.
- **OrangeFox 12.1:** [OrangeFox sync scripts](https://gitlab.com/OrangeFox/sync) and [OrangeFox build environment scripts](https://gitlab.com/OrangeFox/misc/scripts).
- **PBRP 12.1:** [mlm-games/manifest_pb](https://github.com/mlm-games/manifest_pb) — branch `android-12.1`.

## Build using GitHub Actions

### 1. Fork the repository

1. Open [this repository](https://github.com/SPEEDFIRE7/android_device_recoveries_CPH2185).
2. Press **Fork** and create a fork under your GitHub account.
3. In your fork, open **Settings → Branches** and set **recoveries_builder** as the default branch. The manual Run workflow option is exposed when the workflow file is present on the default branch.
4. Register your Ubuntu 24.04 self-hosted runner with that fork/repository and make sure it has the `namespace-profile-speed` label. A runner attached only to the original repository is not automatically available to a fork.
5. Open **Settings → Actions → General**.
6. Under **Actions permissions**, allow the actions you trust and keep the workflow token permissions at least **Read and write permissions** so the release step can publish build files.

### 2. Enable Actions workflows

1. Open the **Actions** tab in your fork.
2. If GitHub shows **I understand my workflows, go ahead and enable them**, press it.
3. Confirm that the three workflows below are listed:
   - [Build TWRP](.github/workflows/build-twrp.yml)
   - [Build OrangeFox](.github/workflows/build-orangefox.yml)
   - [Build PBRP](.github/workflows/build-pbrp.yml)

### 3. Run a build

1. Open the **Actions** tab.
2. Select the recovery workflow you want.
3. Press **Run workflow** and choose the `recoveries_builder` branch.
4. Press **Run workflow** again to start the build.
5. When the run succeeds, open its **Releases** link to get the generated image and any installer ZIP produced by the build.

Each workflow builds only its own recovery and runs on the Ubuntu 24.04 self-hosted runner with the `namespace-profile-speed` label.

## Important notes

- The workflows clone the matching source branch listed above; they do not rewrite or push changes to the device-tree branches.
- PBRP applies its torch-path compatibility adjustment only to the temporary Actions checkout. The source branch is not modified.
- The workflows produce recovery build files; they do not flash a phone or change its partitions.
- A successful workflow run is not a guarantee that an image is safe for every device configuration. Verify the output and device compatibility before flashing.
- If GitHub reports that no runner matches `namespace-profile-speed`, verify that your Ubuntu 24.04 runner is online and registered with the repository where the workflow is running, and that the label is spelled exactly the same.
