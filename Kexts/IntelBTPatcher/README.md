# IntelBTPatcher.kext

**Version:** 2.4.0
**Source:** [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases)
**Required by:** Z390 Sequoia

## Purpose

Patches Intel Bluetooth transport drivers for macOS compatibility. Fixes issues with how macOS communicates with Intel Bluetooth hardware.

## Notes

- Part of the OpenIntelWireless IntelBluetoothFirmware release
- Must be loaded alongside **IntelBluetoothFirmware.kext** and **BlueToolFixup.kext**
- Required for Intel 9560 CNVi Bluetooth to function correctly
