# USBPower.kext

**Version:** 1.0
**Source:** Custom
**Required by:** Z390 Sequoia

## Purpose

Custom USB power and port type configuration for Gigabyte Z390 AORUS PRO WIFI.

- Sets correct port types (USB 2.0, 3.0, internal HS14 for Bluetooth, etc.)
- Configures USB power delivery
- Works alongside SSDT-RHUB.aml to expose hidden ports

## Notes

- Z390-specific — port layout differs from H310
- H310 uses **USBMap.kext** instead
- SSDT-RHUB.aml is required alongside this for Bluetooth to work
