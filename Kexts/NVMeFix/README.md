# NVMeFix.kext

**Version:** 1.1.3
**Source:** [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix/releases)
**Required by:** Z390 Sequoia

## Purpose

Power management and initialization fix for NVMe SSDs on non-Apple hardware. Fixes:

- **Power state transitions** — prevents boot hangs related to NVMe power management
- **Initialization timing** — fixes NVMe drive detection issues
- **Energy savings** — enables proper idle power states

## Notes

- Essential for the NVMe boot drive (WD Blue SN570) on this Z390 build
- Works as a Lilu plugin
