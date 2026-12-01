# Ps4-kernel-for-Android
Android TV for PS4 Pro (Baikal / External USB Edition)
​Boot Android TV (based on odiecay/android-tv-ps4) on a jailbroken PS4 Pro (Baikal southbridge + Gladius GPU) directly from an external USB drive, powered by a custom Linux 7.3.4 Strawberry kernel.
​Credits & Upstream Projects
​OS, Runtime, Graphics Adaptations & Android TV Port: odiecay/android-tv-ps4 — all Android system/vendor/product images, gralloc, composer, libatv-display-modes.so, Mesa Gladius raster patches, and initramfs runtime scripts belong to the upstream project.
​Base PS4 Linux 7.3.4 Kernel: rmuxnet/linux (ps4/7.3.4) (Strawberry Kernel).
​Root (Optional): topjohnwu/Magisk.
​Tested Hardware
​Console: PS4 Pro — Baikal southbridge, AMD Gladius GPU (0x1002:0x9924)
​Wi-Fi / Bluetooth: MediaTek MT7668 SDIO (0x037a:0x7608 / 0x037a:0x7668)
​Storage: External USB drive (MBR: 100 MB FAT32 PS4BOOT + ext4 ps4android)
​Repository Layout

---

### External USB Installation (Experimental)

> **Prerequisites:** A jailbroken PS4 (GoldHEN) with a PS4 Linux payload, a USB drive (**USB 3.0** recommended for 4K 60fps; **USB 2.0** works well at 2K 60fps), and the base Android TV images from [`odiecay/android-tv-ps4`](https://github.com/odiecay/android-tv-ps4/releases).

1. **Partition the USB Drive (MBR):**
   - **Partition 1 (`PS4BOOT`):** ~100 MB, **FAT32**
   - **Partition 2 (`ps4android`):** Remaining space, **ext4**
2. **Set Up `PS4BOOT` (FAT32):**
   - Copy `bzImage` and `bootargs.txt` from this release to the root of `PS4BOOT` *(edit `cfg80211.ieee80211_regdom=IN` in `bootargs.txt` to your country code if needed)*.
   - Copy your `initramfs.cpio.gz` (configured for external USB boot, `xt_quota2.ko`, and Gladius `amdgpu` firmware) to `PS4BOOT`.
3. **Set Up `ps4android` (ext4):**
   - Place your Android TV runtime files under `/app/ps4-android/` (`system.img`, `bundled-apps/`, etc.) and ensure readable permissions (`chmod -R a+rX`).
4. **Boot:**
   - Plug the USB drive into your PS4, enable **GoldHEN**, and run your **PS4 Linux** payload.

---

### Reporting Bugs
If you hit an issue or test on another southbridge (**Aeolia** / **Belize**), please open an issue on this repository (or PM me on Discord) with:
- **Console Details:** PS4 model (Fat / Slim / Pro), firmware & GoldHEN version, and Southbridge (check PS4 *Settings → System → System Information*).
- **Storage:** USB 2.0 or USB 3.0 drive.
- **Issue:** Black screen, boot loop, Wi-Fi/BT, audio, or app crash.
- **Logs (if ADB connects):** Attach `adb shell dmesg` and `adb logcat -d -b crash,main` output.

#### Southbridge, GPU & Wi-Fi Drivers
- **Aeolia & Belize (GPU & Marvell Wi-Fi):** Both GPU (`amdgpu`) and Marvell (`mwifiex`) Wi-Fi drivers are already built into `bzImage` (with Liverpool/Gladius and Marvell firmware inside `initramfs.cpio.gz`). For **Aeolia** or any **Marvell-based** console, you don't need to copy any extra Wi-Fi driver file.
- **Baikal & Newer Belize (MediaTek MT7668 Wi-Fi):** You **must** also copy `mt7668-wifi.tar.gz` into `/app/ps4-android/` on the ext4 partition (it loads automatically when MT7668 `0x037a:0x7608` is detected).

### `ps4android` (ext4 Partition) Setup & Wi-Fi Files

Create `/app/ps4-android/` on the ext4 partition with these files:

```text
ps4android (ext4)/
└── app/
    └── ps4-android/
        ├── system.img               # Extracted from system.sfs
        ├── bundled-apps/            # Extracted from bundled-apps.sfs (run: chmod -R a+rX bundled-apps/)
        ├── libgallium-baseline.so   # 64-bit PS4 Mesa/Gallium graphics library
        ├── ndk-translation.tar.gz   # ARM native-bridge support
        ├── mt7668-wifi.tar.gz       # Required ONLY for MediaTek MT7668 (Baikal / late Belize)
        ├── data-gib.txt             # Userdata size in GiB (e.g. 32)
        ├── ready                    # Installation marker file
        │
        ├── data.img                 # (Auto-created on first boot) 32 GiB sparse ext4 userdata
        ├── data-ready               # (Auto-created on first boot) Userdata completion marker
        ├── device-id                # (Auto-created on first boot) Random device ID
        └── logs/                    # (Auto-created on boot) Runtime & previous boot logs
```

## Tested & Screenshots

Tested on **PS4 Pro — Baikal B1 (`0x30201`)**, FW `12.00` (`GoldHEN v2.4b18.14`) via external USB 2.0.

| Android TV Home | Installed Apps |
| :---: | :---: |
| <img src='20261130_210027.jpg'> | <img src='20261130_210041.jpg'> |

| Magisk 31.1 (`Ramdisk: Yes`) | Magisk Superuser |
| :---: | :---: |
| <img src='20261130_210055.jpg'> | <img src='20261130_210109.jpg'> |

| Root Verification | Network & Wi-Fi |
| :---: | :---: |
| <img src='20261130_210119.jpg'> | <img src='20261130_210144.jpg'> |

| About (`PlayStation 4` / Android TV 13) | Bluetooth Audio & Controller |
| :---: | :---: |
| <img src='20261130_210206.jpg'> | <img src='20261130_210217.jpg'> |

<details>
<summary>PS4 System Information (Baikal B1 0x30201)</summary>

<img src='20261130_210417.jpg'>

</details>

### USB Pendrive & Partition Layout

| USB Screenshot 1 | USB Screenshot 2 |
| :---: | :---: |
| <img src='Screenshot_20261201_153454_NTFS Reader.jpg'> | <img src='Screenshot_20261201_153459_NTFS Reader.jpg'> |

| USB Screenshot 3 | USB Screenshot 4 |
| :---: | :---: |
| <img src='Screenshot_20261201_153514_NTFS Reader.jpg'> | <img src='Screenshot_20261201_153522_NTFS Reader.jpg'> |
