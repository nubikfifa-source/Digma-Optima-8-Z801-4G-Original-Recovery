# Digma Optima 8 Z801 4G (TS8227PL) — Original Recovery, Firmware & TWRP Builder

This repository contains the original stock partition dumps (`recovery.img`, `boot.img`, `vbmeta.img`) extracted directly from the factory firmware of the **Digma Optima 8 Z801 4G** tablet (Model: **TS8227PL**), powered by the **Unisoc (Spreadtrum) SC9863A** chipset, along with automated **GitHub Actions** workflows for building custom **TWRP Recovery** from source and compiling standalone **spd_dump** binaries.

* **4PDA Firmware & Discussion Thread:** [Digma Optima 8 Z801 4G — Прошивки (4PDA Topic #1130569)](https://4pda.to/forum/index.php?showtopic=1130569)
* **Stock Firmware Files (Release 1.0):** [Download Original Images (Rev. 1)](https://github.com)

---

### ⚠️ IMPORTANT: Hardware Revision Compatibility & Disclaimer
* **Target Hardware:** All binaries, partition dumps, and generated device trees in this repository are strictly intended for **Revision 1 (Rev. 1)** of the **Digma Optima 8 Z801 4G (TS8227PL)** tablet.
* **Do NOT flash on Rev. 2+:** Do not attempt to flash these images onto Revision 2 (Rev. 2) or any other hardware variants. Flashing mismatched partitions on Unisoc SC9863A devices will cause a hard brick (permanent bootloop or black screen).
* **Use at Your Own Risk:** Flashing custom recoveries, modifying `vbmeta`, or rooting your device carries an inherent risk of damaging your tablet. You proceed entirely at your own risk.

---

### 📋 Device & Hardware Specifications
* **Brand:** Digma
* **Model:** Optima 8 Z801 4G
* **Board / Model Code:** TS8227PL
* **Hardware Revision:** Revision 1 (Rev. 1)
* **SoC / Chipset:** Unisoc (Spreadtrum) SC9863A (Octa-core Cortex-A55, ARM64)

---

### 📦 Included Files & GitHub Actions Workflows

#### 1. Stock Partition Images (`Releases -> 1.0`)
* `recovery.img` — Factory stock recovery image (used as the baseline for generating TWRP device trees via `twrpdtgen` and restoring the stock recovery environment).
* `boot.img` — Stock Linux kernel and ramdisk (ready to be patched with **Magisk** for root access).
* `vbmeta.img` — Stock Android Verified Boot (AVB) metadata image.

#### 2. Automated Workflows (`.github/workflows/`)
* **TWRP Recovery Builder:** Automatically fetches the stock `recovery.img`, generates an up-to-date device tree using `twrpdtgen`, applies Unisoc SC9863A display/backlight fixes (`sprd_backlight`, `RGBX_8888`, LZMA ramdisk compression), and compiles a bootable `recovery.img` from minimal TWRP sources.
* **Portable `spd_dump` Builder (Intel macOS x86_64):** Compiles a standalone `spd_dump` (`spreadtrum_flash`) executable with statically linked `libusb` for flashing and dumping partitions in BROM / FDL mode without external dependencies.

---

### 🛠️ Quick Guide: Disabling AVB / `dm-verity` & Rooting (Magisk)
Before flashing a Magisk-patched `boot.img` or a custom `recovery.img` on Unisoc SC9863A, Android Verified Boot (`vbmeta`) must be disabled so U-Boot does not block the modified images:

1. **Patch `vbmeta.img` to disable verification (`flags = 0x03` at offset `0x78`):**
   ```bash
   cp vbmeta.img vbmeta_disabled.img && \
   printf '\x00\x00\x00\x03' | dd of=vbmeta_disabled.img bs=1 seek=120 count=4 conv=notrunc
   ```
2. **Patch `boot.img` in the Magisk app** on your tablet to get `magisk_patched.img`.
3. **Enter BROM / Download Mode:** Power off the tablet completely (use the physical **Reset** pinhole if frozen), hold **Volume Down (-)**, and connect the USB cable to your PC/Mac.
4. **Flash via `spd_dump`:** Write `vbmeta_disabled.img` to the `vbmeta` partition and `magisk_patched.img` to `boot` (or custom TWRP to `recovery`).
5. *(Optional)* If the device hangs on the boot logo after disabling `dm-verity`, boot into stock recovery and perform a **Wipe data / Factory reset**.
