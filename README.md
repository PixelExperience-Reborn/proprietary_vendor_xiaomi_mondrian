# PixelExperience-Reborn — Xiaomi mondrian proprietary vendor

Android 17 vendor files for **POCO F5 Pro / Redmi K60 (mondrian, SM8475)** only:
mondrian device-specific files (camera HAL and sensor modules, DSP modules, sensor/audio configuration and calibration, fingerprint, touch firmware, IR, battery authentication).

## What is (and is not) committed here

The closed Xiaomi/Qualcomm binaries are **not committed**: the project has no
permission to redistribute them (see
`device/xiaomi/sm8450-common/docs/HARDWARE_CONTRACT.md`). They are listed with
their SHA-256 in `device/xiaomi/mondrian/proprietary-files.txt` and reproduced
from the official Xiaomi OTA **OS3.0.8.0.VMNCNXM** pinned in
`device/xiaomi/sm8450-common/proprietary/ota-source.json`:

```
python3 device/xiaomi/sm8450-common/tools/extract_proprietary.py
```

The tool writes `proprietary/vendor/...` and `proprietary/provenance.json`
into this directory and refuses any file whose hash differs from the list.
`proprietary/` is ignored by git.

Method, exclusions and compatibility evidence:
`device/xiaomi/sm8450-common/docs/PROPRIETARY_FILES.md`.

## Build rules

`Android.bp`, `Android.mk`, `mondrian-vendor.mk` and `BoardConfigVendor.mk`
are generated from the device's `proprietary-files.txt` by
`device/xiaomi/mondrian/setup-makefiles.py` (the organization's
`tools/extract-utils`), after `tools/extract_proprietary.py` has
reproduced the files from the OTA and applied the declared fixups (the
Android 12 `android.*-ndk_platform` library names become the Android 17
`-ndk` names). Regenerate them whenever a list changes; never edit them
by hand.

## MIUI Camera

The camera app comes from another official OTA: MIUI Camera 5.3 of the Xiaomi 12
(cupid) global firmware OS2.0.209.0.VLCMIXM, pinned in
`device/xiaomi/mondrian/miuicamera/ota-source.json` and
`device/xiaomi/mondrian/miuicamera/proprietary-files.txt`:

```
python3 device/xiaomi/sm8450-common/tools/extract_proprietary.py \
    --source device/xiaomi/mondrian/miuicamera/ota-source.json \
    --list device/xiaomi/mondrian/miuicamera/proprietary-files.txt=vendor/xiaomi/mondrian/miuicamera
```

`miuicamera/proprietary/` is ignored by git. `miuicamera/Android.bp` is written by
hand: it applies the smali patches of `device/xiaomi/mondrian/miuicamera/patches`
at build time and installs the result, signed with the platform certificate.
