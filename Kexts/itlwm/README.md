# itlwm.kext

**Version:** 2.3.0
**Source:** [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm/releases)
**Required by:** Z390 Sequoia

## Purpose

Intel WiFi driver for macOS. Enables WiFi on Intel Wireless-AC 9560 (CNVi) and other supported Intel adapters.

## How It Works

- Creates a **virtual Ethernet interface** (not native AirPort)
- Requires **HeliPort.app v1.5.0** for network management (menu bar app)
- Not compatible with `AirportItlwm.kext` (not available for Sequoia)

## Notes

- Z390-specific — H310 builds have no WiFi hardware
- HeliPort must be set to launch at login (create LaunchAgent)
- Supports WPA/WPA2/WPA3
- Stable for daily use but not as seamless as native AirPort
