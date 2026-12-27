# Vendor Blobs — Xiaomi Redmi Pad SE (`xun`)

Blob proprietari, firmware perangkat keras, serta konfigurasi **XiaomiDolby** untuk **Xiaomi Redmi Pad SE (`xun`, SM6225)** berbasis **HyperOS 2 `OS2.0.209.0.VMUMIXM`**, disiapkan untuk **LineageOS 24.0 (Android 17 / `cp2a`)**.

> Berisi `1.413` file proprietari (`proprietary/`). Manifest lokal: [utrcepu/local_manifests](https://github.com/utrcepu/local_manifests) · Halaman rilis: [utrcepu.github.io](https://utrcepu.github.io/)

## Perubahan & Pembersihan Utama (`lineage-24.0`)

- **Wi-Fi Only Cleanup:** menghapus 9 APK seluler yang tidak terpakai pada tablet Wi-Fi Only serta properti ODM usang (`.qtidataservices` tetap dipertahankan hanya untuk dependensi `CACertService`).
- **Kompatibilitas ELF Android 17 (WFD / QCC):**
  - Menggunakan `libprotobuf-cpp-full-21.7` & `libprotobuf-cpp-lite-3.9.1-vendorcompat` dari `hardware/lineage/compat`.
  - `libwfdmmsrc_system.so` dipatch dengan `DT_NEEDED: libaudiobase.so` untuk bekerja bersama trampoline `libwfd_audio_shim` di device tree.
- **XiaomiDolby Utuh:** `proprietary/vendor/etc/dolby/dax-default.xml` dibiarkan **100% asli tanpa modifikasi** (SHA-256 `e13adbd04176b5edba1a597a3d157b144f0ce21681cb6ab47451273b4fc29400`), aktif via `DAP_offload`.

## Firmware Touchscreen Multi-Panel (Unified Build)

Seluruh varian firmware sentuh dibundel bersama di `proprietary/vendor/firmware/` (`~672 KB` total) untuk dipasangkan dengan modul `.ko` di [android_device_xiaomi_xun-kernel](https://github.com/utrcepu/android_device_xiaomi_xun-kernel):

| File Firmware | Panel / IC | Ukuran |
| :--- | :--- | :--- |
| `novatek_ts_fw_tianma.bin` | Tianma (`NT36532`) | `240 KB` |
| `novatek_ts_mp_tianma.bin` | Tianma MP test (`NT36532`) | `240 KB` |
| `focaltech_ts_fw_huaxing_ft8203.bin` | Huaxing (`FT8203` TDDI) | `96 KB` |
| `focaltech_ts_fw_boe_ft8203.bin` | BOE (`FT8203` TDDI) | `95 KB` |

## Repositori Terkait

- Device tree: [utrcepu/android_device_xiaomi_xun](https://github.com/utrcepu/android_device_xiaomi_xun)
- Kernel prebuilt: [utrcepu/android_device_xiaomi_xun-kernel](https://github.com/utrcepu/android_device_xiaomi_xun-kernel)
- SEPolicy Xiaomi: [utrcepu/android_device_xiaomi_sepolicy](https://github.com/utrcepu/android_device_xiaomi_sepolicy)

## Kredit

Blob proprietari berasal dari firmware resmi Xiaomi **HyperOS 2 `OS2.0.209.0.VMUMIXM`**.
