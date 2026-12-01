# ThinkPad Helix — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad Helix** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad Helix 2nd** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-Helix-Hackintosh-EFI/releases/download/latest/ThinkPad-Helix-2nd-EFI.7z) · [Details](https://ocboot.com/thinkpad-helix-2nd-efi/) |

## Model Notes & BIOS Settings

### ThinkPad Helix 2nd

ThinkPad Helix 2nd (Core M-5Y71, Broadwell-Y 2-in-1 tablet) Hackintosh running macOS Monterey 12.7.6. iGPU, audio, USB, battery, keyboard, trackpad, Bluetooth, and Wi-Fi are all working; no Ethernet port on this model.

Notes: Display artifacts/garbled screen may occur during installation—refer to the workaround included in the EFI package. This model supports up to Monterey 12 maximum.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-Helix-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
