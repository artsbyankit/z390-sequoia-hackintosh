# IntelBluetoothFirmware.kext

**Version:** 2.4.0
**Source:** [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases)
**Required by:** Z390 Sequoia

## Purpose

Uploads firmware to Intel Bluetooth controllers, enabling Bluetooth functionality on supported Intel wireless cards (including Intel 9560 CNVi).

## Notes

- Must be used with **IntelBTPatcher.kext** + **BlueToolFixup.kext** (all 3 are required)
- The official release from OpenIntelWireless (~11.5MB) — NOT the stripped version
- Works alongside itlwm.kext for full WiFi + BT on Intel 9560
- SSDT-RHUB.aml must be present to expose the USB port for the BT controller
- NVRAM entries `bluetoothExternalDongleFailed` and `bluetoothInternalControllerInfo` may need to be deleted for proper initialization
