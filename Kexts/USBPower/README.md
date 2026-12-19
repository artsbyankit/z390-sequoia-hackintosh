# USBPower.kext

**Version:** 1.1
**Source:** Custom (plist-only kext, no binary)
**Required by:** Z390 Sequoia

## Purpose

USB port map for the Gigabyte Z390 AORUS PRO WIFI. macOS allows 15 ports per USB controller; this map picks the 15 that matter and sets their connector types.

| Sockets | Ports | Speed |
|---------|-------|-------|
| 5 blue/red sockets on the back | HS03/04/05/07/08 + SS03/04/05/07/08 | USB 3 |
| 4 black sockets on the back (internal hub) | HS13 | USB 2 |
| 2 front-panel sockets | HS09, HS10 | USB 2 only |
| Back Type-C | SS06 | USB 3 devices only — not verified |
| Intel Bluetooth | HS14 (internal) | — |

Left out: internal USB 2 header hub (HS11), RGB Fusion controller (HS12), front Type-C header.

## Notes

- Matches SMBIOS `iMac19,1` and `Macmini8,1`. For any other SMBIOS, change the `model` key in `Info.plist`.
- SSDT-RHUB.aml is required alongside this: it disables the firmware's own port list so this map is used.
- The USB 2 ports were found by plugging a device into every socket; the USB 3 ports are paired by Intel's usual numbering (HSnn ↔ SSnn).
- Different case wiring or priorities? Remap with [USBToolBox](https://github.com/USBToolBox/tool).
