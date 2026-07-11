# AppleALC.kext

**Version:** 1.9.7
**Source:** [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC/releases)
**Required by:** H310 Sequoia, Z390 Sequoia

## Purpose

Enables onboard audio by injecting AppleHDA patches for specific audio codecs. Works by hooking into AppleHDA.kext (present in macOS Sequoia).

## Layout-IDs

| Codec | Layout-ID | Builds |
|-------|-----------|--------|
| Realtek ALC662 | 11 | H310 Sequoia |
| Realtek ALC1220-VB | 1 | Z390 Sequoia |

## Important

- **Does NOT work on macOS Tahoe** — Apple removed AppleHDA in macOS 26
- Requires `Lilu.kext` to function
- Try alternate layout-IDs if audio doesn't work (5, 7, 11, 13, 28, 31 for ALC662; 7, 11, 13 for ALC1220)
- Works with **full SIP enabled** on Sequoia
