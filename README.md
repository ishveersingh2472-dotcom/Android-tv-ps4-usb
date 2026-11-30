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

yeah it's ai based description because I am lazy. but it contains all the necessary patch and changes made to kernel with help of ai and making it possible to run Android tv for baikal + (all other southbridges) externally. 
