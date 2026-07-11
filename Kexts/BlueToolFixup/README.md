# BlueToolFixup.kext

**Version:** 2.7.2
**Source:** [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) (included in IntelBluetoothFirmware package)
**Required by:** Z390 Sequoia

## Purpose

Fixes the Bluetooth Userspace tool (BlueTool) to work with third-party Bluetooth controllers. Without it, Bluetooth may show as available but fail to connect or discover devices.

## Notes

- Originally part of BrcmPatchRAM for Broadcom Bluetooth, also required for Intel Bluetooth
- Must be loaded alongside **IntelBluetoothFirmware.kext** and **IntelBTPatcher.kext**
- All 3 kexts are required for Intel 9560 Bluetooth
- Not a Lilu plugin — standalone kext
