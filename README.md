# HP EliteBook AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP EliteBook AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP EliteBook 735 745 755 G6 AMD R7 PRO 3700U** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-AMD-Hackintosh-EFI/releases/download/latest/HP-EliteBook-735-745-755-G6-AMD-R7-PRO-3700U-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-735-745-755-g6-r7-efi/) |

## Model Notes & BIOS Settings

### HP EliteBook 735 745 755 G6 AMD R7 PRO 3700U

In BIOS Security settings, disable both Secure Boot and Legacy Boot.

Most units ship with a Samsung PM981 or Samsung MZVLQ SSD, neither of which supports Hackintosh; you need to replace it or add a second SSD.

Audio cannot be driven; only an external USB audio adapter works.

Bluetooth tested working.

Installs macOS Monterey; this bootloader only supports recovery images.

Multiple config files are included in the bootloader; if the default one does not work, try the others, as AMD laptops are more complex to install.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-EliteBook-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
