# OpenCore 1.0.9 · 组件清单

根据公开版配置和各扩展的 Info.plist 生成。启用状态取自配置，实际加载受内核版本和硬件影响。

## 内核扩展

| 扩展 | 版本 | 配置 | Darwin 内核范围 |
| --- | --- | --- | --- |
| Lilu.kext | 1.7.3 | 启用 | 不限 |
| NMTrust.kext | 1.0.0 | 启用 | 25.0.0 至 25.99.99 |
| AMFIPass.kext | 1.4.1 | 停用 | ≥ 20.0.0 |
| IntelBluetoothFirmware.kext | 2.5.0 | 启用 | 不限 |
| BlueToolFixup.kext | 2.7.3 | 启用 | ≥ 21.0.0 |
| BTLEAdvFixup.kext | 0.9.13 | 启用 | 25.0.0 至 25.99.99 |
| CpuTopologyRebuild.kext | 2.0.2 | 启用 | 不限 |
| IntelBTPatcher.kext | 2.5.0 | 停用 | 不限 |
| NVMeFix.kext | 1.1.4 | 启用 | ≥ 18.0.0 |
| RTL812xLucy.kext | 1.1.1 | 启用 | 不限 |
| RestrictEvents.kext | 1.1.7 | 启用 | 不限 |
| VirtualSMC.kext | 1.3.9 | 启用 | 不限 |
| SMCProcessor.kext | 1.3.9 | 启用 | 不限 |
| SMCSuperIO.kext | 1.3.9 | 启用 | 不限 |
| USBToolBox.kext | 1.2.0 | 启用 | 不限 |
| UTBDefault.kext | 1.0 | 启用 | 不限 |
| WhateverGreen.kext | 1.7.2 | 启用 | 不限 |
| XHCI-unsupported.kext | 0.9.2 | 启用 | 不限 |
| itlwm.kext | 2.3.0 | 停用 | 不限 |
| ForbiddenItlwm.kext | 0.7.0-beta.4 | 启用 | 25.0.0 至 25.99.99 |
| NMHDA.kext | 1.0.0 | 停用 | 24.0.0 至 24.99.99 |

## ACPI

- [SSDT-SBUS.aml](EFI/OC/ACPI/SSDT-SBUS.aml) · 启用
- [SSDT-EC.aml](EFI/OC/ACPI/SSDT-EC.aml) · 启用
- [SSDT-PLUG-ALT.aml](EFI/OC/ACPI/SSDT-PLUG-ALT.aml) · 启用
- [SSDT-RTCAWAC.aml](EFI/OC/ACPI/SSDT-RTCAWAC.aml) · 启用
- [SSDT-USB-Reset.aml](EFI/OC/ACPI/SSDT-USB-Reset.aml) · 启用
- [SSDT-USBX.aml](EFI/OC/ACPI/SSDT-USBX.aml) · 启用

## UEFI 驱动

- [apfs_aligned.efi](EFI/OC/Drivers/apfs_aligned.efi) · 启用
- [HfsPlus.efi](EFI/OC/Drivers/HfsPlus.efi) · 启用
- [OpenCanopy.efi](EFI/OC/Drivers/OpenCanopy.efi) · 启用
- [OpenRuntime.efi](EFI/OC/Drivers/OpenRuntime.efi) · 启用
- [ResetNvramEntry.efi](EFI/OC/Drivers/ResetNvramEntry.efi) · 启用
- [AudioDxe.efi](EFI/OC/Drivers/AudioDxe.efi) · 启用

## 维护菜单

- [NullMothSafe.efi](EFI/OC/Tools/NullMothSafe.efi) · 启用 1401: Remove NVIDIA driver
- [NullMothSafe.efi](EFI/OC/Tools/NullMothSafe.efi) · 启用 1401: Start once without NVIDIA driver

## 上游项目

[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) · [OcBinaryData](https://github.com/acidanthera/OcBinaryData) · [Lilu](https://github.com/acidanthera/Lilu) · [WhateverGreen](https://github.com/acidanthera/WhateverGreen) · [VirtualSMC](https://github.com/acidanthera/VirtualSMC) · [RestrictEvents](https://github.com/acidanthera/RestrictEvents) · [NVMeFix](https://github.com/acidanthera/NVMeFix) · [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) · [itlwm](https://github.com/OpenIntelWireless/itlwm) · [ForbiddenItlwm 与 BTLEAdvFixup](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.7.0-beta.4) · [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) · [kext](https://github.com/USBToolBox/kext) · [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)
