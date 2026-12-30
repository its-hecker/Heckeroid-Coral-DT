# Heckeroid OS — Coral Device Tree (`device/google/coral`)

Device tree for the **Google Pixel 4 XL (`coral`)** (and shared `floral` platform) on **Heckeroid OS** (LineageOS `lineage-24.0` / Android 17).

| Field | Value |
| :--- | :--- |
| **Device** | Google Pixel 4 XL (`coral`) / Pixel 4 (`flame` shared base) |
| **Upstream Base** | [`LineageOS/android_device_google_coral`](https://github.com/LineageOS/android_device_google_coral) (`lineage-24.0`) |
| **Branch** | `lineage-24.0` |
| **Checkout Path** | `device/google/coral` |

---

## Changes vs. Upstream

- **`BoardConfig-common.mk`** includes Heckeroid OS board configuration for the Suite, Motion Sense, and 3D Face ID plugins:
  ```makefile
  # Heckeroid OS suite, Motion Sense and 3D Face ID plugins
  -include vendor/hecker/floral/suite/rom/BoardConfig.mk
  ```
- Upstream LineageOS device configs, overlays, SELinux policies, audio/sensor configs, and `extract-files.py` are kept intact.

> [!NOTE]
> The Heckeroid OS product target (`heckeroid_coral`) is defined in [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) at `rom/products/heckeroid_coral.mk` rather than in this tree.

---

## Sync & Build

This repository is synced automatically by [`Heckeroid-OS-Coral-Local-Manifest`](https://github.com/its-hecker/Heckeroid-OS-Coral-Local-Manifest):

```bash
mkdir -p ~/heckeroid-coral
cd ~/heckeroid-coral
repo init -u https://github.com/its-hecker/heckeroid_android.git -b lineage-24.0 --git-lfs
git clone https://github.com/its-hecker/Heckeroid-OS-Coral-Local-Manifest.git .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags -j$(nproc)
bash .repo/local_manifests/build.sh
```

---

## Related Repositories

- [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) — Hub README, suite app, and `heckeroid_coral.mk`
- [`Heckeroid-Coral-Vendor`](https://github.com/its-hecker/Heckeroid-Coral-Vendor) — Proprietary vendor blobs (`vendor/google/coral`)
- [`Heckeroid-Floral-Kernel`](https://github.com/its-hecker/Heckeroid-Floral-Kernel) — `msm-4.14` kernel (`kernel/google/msm-4.14`)
- [`floral-motionsense-plugin`](https://github.com/its-hecker/floral-motionsense-plugin) — Motion Sense integration
- [`floral-3D-faceid-plugin`](https://github.com/its-hecker/floral-3D-faceid-plugin) — Hardware 3D Face ID integration

---

## Credits

Based on [`LineageOS/android_device_google_coral`](https://github.com/LineageOS/android_device_google_coral). Maintained for Heckeroid OS by [Hecker (`its-hecker`)](https://github.com/its-hecker).
