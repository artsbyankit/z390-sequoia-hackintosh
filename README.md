# Z390 Hackintosh Guide — macOS Sequoia (Long-Term Stable Build)

> **System:** Gigabyte Z390 AORUS PRO WIFI + i7-9700K + RX 6600 XT
> **macOS:** Sequoia 15.7.7 (Build 24G720)
> **OpenCore:** 1.0.x (RELEASE)
> **Built with:** [OpenCode](https://opencode.ai)
> **Status:** Finalized — stable for daily use

---

## Table of Contents

1. [Hardware Specifications](#hardware-specifications)
2. [The RAM Issue — 64GB Configuration](#the-ram-issue--64gb-configuration)
3. [Known Issues — Sleep & Hibernation](#known-issues--sleep--hibernation)
4. [About OpenCode](#about-opencode)
5. [BIOS Settings (Gigabyte Z390 AORUS PRO WIFI)](#bios-settings-gigabyte-z390-aorus-pro-wifi)
6. [Tools You Need](#tools-you-need)
7. [EFI Directory Structure](#efi-directory-structure)
8. [Kexts Required](#kexts-required)
9. [SSDTs Required](#ssdts-required)
10. [Firmware Drivers](#firmware-drivers)
11. [Config.plist — Complete Reference](#configplist--complete-reference)
12. [Installation Process](#installation-process)
13. [Post-Install — Audio](#post-install--audio)
14. [Post-Install — WiFi (Intel 9560 CNVi)](#post-install--wifi-intel-9560-cnvi)
15. [Post-Install — Bluetooth (Intel 9560 CNVi)](#post-install--bluetooth-intel-9560-cnvi)
16. [Post-Install — SMBIOS Refinement](#post-install--smbios-refinement)
17. [Troubleshooting](#troubleshooting)
18. [Current System State](#current-system-state)
19. [Key Differences from H310 Build](#key-differences-from-h310-build)
20. [Download Links](#download-links)
21. [Long-Term Maintenance](#long-term-maintenance)

---

## Why Sequoia Over Tahoe?

> **Personal Experience:** I've run both macOS Tahoe and Sequoia extensively on these builds. Here's why Sequoia wins:

| Factor | Sequoia (15.7.7) | Tahoe (26.2) |
|--------|-----------------|---------------|
| **Snappiness** | Fast, responsive UI | Slower, icons lag |
| **Audio** | AppleALC (full SIP) | VoodooHDA + SIP hack |
| **Adobe CC (Cracked)** | Fully compatible | Many apps break |
| **WhateverGreen** | Full GPU support | AMD connector issues |
| **WiFi/BT** | Stable (itlwm + IntelBT) | Experimental |
| **Overall Stability** | Rock solid for daily use | More bugs |
| **Hackintosh Community** | Mature, well-documented | Newer, fewer solutions |

**This is my finalized build for the next 2-3 years** until I get Apple Silicon hardware. Once you try Tahoe's "liquid glass" UI, the novelty wears off — and you're left with a slower, buggier experience. Sequoia is simply the better choice for a daily driver.

---

## Hardware Specifications

| Component | Model | macOS Status |
|-----------|-------|-------------|
| **Motherboard** | Gigabyte Z390 AORUS PRO WIFI Rev 1.0 | Z390 chipset, native NVRAM |
| **CPU** | Intel Core i7-9700K (8C/8T, 3.6GHz) | Native (UHD 630 iGPU) |
| **GPU** | AMD Radeon RX 6600 XT (8GB) — Navi 23 | Needs `agdpmod=pikera` |
| **iGPU** | Intel UHD Graphics 630 (compute only) | Desktop framebuffer |
| **RAM** | 64GB DDR4 (4x Corsair Vengeance LPX 16GB @ 3000MHz) | See RAM Issue below |
| **NVMe (macOS)** | WD Blue SN570 1TB | TRIM enabled |
| **SATA SSD (Win11)** | SK hynix SC311 128GB | Dual boot |
| **SATA HDD** | WDC WD10JPVX 1TB (ExFAT) | Shared storage |
| **SATA HDD** | Seagate ST380211AS 80GB (ExFAT) | Shared storage |
| **Audio** | Realtek ALC1220-VB | AppleALC 1.9.7 + alcid=1 |
| **Ethernet** | Intel I219-V GbE LAN | IntelMausi 1.0.7 |
| **WiFi** | Intel Wireless-AC 9560 (CNVi) | itlwm 2.3.0 + HeliPort 1.5.0 |
| **Bluetooth** | Intel BT 5 (CNVi) — USB 0x8087,0x0AAA | IntelBluetoothFirmware 2.4.0 |
| **Display 1** | Acer XZ306CX (2560x1080 @ 200Hz DP) | |
| **Display 2** | LG E1941 (1366x768 @ 60Hz) | |

---

## The RAM Issue — 64GB Configuration

> **DDR4 Speed Depends on DIMM Count**

| Configuration | RAM Kit | Max Stable Speed | Works? |
|-------------|---------|-----------------|--------|
| **32GB (2x16GB)** | Corsair Vengeance LPX 3000MHz | **3000MHz** | Full XMP speed! |
| **64GB (4x16GB)** | Corsair Vengeance LPX 3000MHz | **2666MHz** | Must downclock |

### Why 64GB Limits to 2666MHz

- **i7-9700K memory controller:** Officially supports DDR4-2666 per Intel ARK. Running 4 dual-rank DIMMs stresses the controller far more than 2 sticks.
- **4 DIMMs = more load:** Even high-end boards struggle with 4 sticks at rated XMP. The memory controller has to drive twice the electrical load.
- **2 DIMMs = no problem:** With just 2x16GB, the controller easily hits 3000MHz. XMP Profile 1 works flawlessly.

### The Fix for 64GB

> **Tip:** Manual Setting at 2666MHz

```
BIOS → M.I.T. → Advanced Memory Settings
- System Memory Multiplier → 26.66 (2666MHz)
- Memory Voltage → 1.20V
- All other timings → Auto
```

Or: Enable XMP Profile 1, then manually override the multiplier to 26.66.

### Performance Impact (64GB at 2666MHz vs 3000MHz)

| Workload | Difference |
|----------|-----------|
| Real-world tasks | ~2-5% slower |
| Synthetic benchmarks | ~5-8% slower |
| Gaming at 1440p | ~2% slower (GPU bottlenecked) |

**For daily use, the difference is barely noticeable. Stability > speed.**

---

## Known Issues — Sleep & Hibernation

> **Common Hackintosh Limitation on Z390**

### Sleep

| Feature | Status |
|---------|--------|
| Manual sleep (Apple menu → Sleep) | **Does not work** |
| Automatic sleep (timer) | **Does not work** |
| Display sleep | Works |
| Wake from USB/Bluetooth | Does not wake |

### Hibernation

| Feature | Status |
|---------|--------|
| Hibernate (mode 3/25) | **Does not work** |
| Safe Sleep | Does not work |

### Why This Happens

This is a **very common issue with Z390 Hackintosh builds**, especially Gigabyte boards. The root causes:

1. **ACPI power state mapping** — macOS expects specific sleep/wake ACPI methods that Z390 firmware doesn't fully implement
2. **USB wake support** — Intel 300-series USB controllers don't map cleanly to macOS USB power management
3. **GPU power state** — RX 6600 XT (Navi 23) doesn't fully support macOS sleep power states on non-Apple hardware
4. **Intel I219-V Ethernet** — Doesn't support magic packet wake in Hackintosh configuration

### What Works

- Turning off display (display sleep via System Settings → Lock Screen)
- Manually turning off monitor(s) when not in use
- Leaving the system running 24/7 (idle power draw is low)
- Logging out / locking screen when away

### Mitigation

```bash
# Disable sleep entirely (system will stay on)
sudo pmset -a sleep 0
sudo pmset -a hibernatemode 0
sudo pmset -a disablesleep 1

# Display sleep only (safe)
sudo pmset -a displaysleep 10    # 10 minutes
```

### Bottom Line

> **Info:** This is a known limitation across all Z390 Hackintosh builds. It's not unique to this guide or this hardware. Everything else works perfectly. If sleep is critical for you, consider real Mac hardware or a different motherboard/chipset.

---

## About OpenCode

> **Important:** This Entire Hackintosh Was Built with [OpenCode](https://opencode.ai)
>
> OpenCode handled the complete build process — from blank EFI to fully working system with WiFi, Bluetooth, audio, and GPU acceleration. It is genuinely the best tool for Hackintosh.

| Task | How OpenCode Handled It |
|------|------------------------|
| **EFI creation** | Generated everything from scratch — never opened a config.plist |
| **H310 to Z390 adaptation** | Changed every component correctly (booter quirks, kexts, SSDTs) |
| **SetupVirtualMap fix** | Caught that Gigabyte Z390 needs this (kernel panic without it) |
| **USBPorts correction** | Replaced wrong AORUS ULTRA port map with correct PRO WIFI one |
| **Ethernet swap** | RealtekRTL8111 → IntelMausi for Intel I219-V controller |
| **AppleALC config** | Set alcid=1 for ALC1220 |
| **Bluetooth NVRAM fix** | Diagnosed and fixed Sequoia BT initialization bug |
| **All debugging** | IORegistry checks, kextstat, nvram inspection |

> *I tried other AIs before OpenCode. Nothing comes close. OpenCode understood the hardware differences between H310 and Z390, made architectural decisions about SSDTs, and caught critical bugs. The EFI it produced is the most polished I've ever had.*

---

## BIOS Settings (Gigabyte Z390 AORUS PRO WIFI)

Press `Del` at boot. Reset to optimized defaults first.

### Disable

| Setting | Location | Why |
|---------|----------|-----|
| Fast Boot | BIOS → Boot | Skips checks |
| Secure Boot | BIOS → BIOS | Blocks OpenCore |
| **CSM** | **BIOS → Boot** | **Must be OFF** — `gIO` errors |
| VT-d | BIOS → Peripherals | Keep ON if `DisableIoMapper=true` |
| Intel SGX | BIOS → Security | Not supported |
| Intel Platform Trust | BIOS → Security | Not supported |
| CFG Lock | BIOS → Advanced → Misc | **Must be OFF** |
| Thunderbolt | BIOS → Peripherals | Disable for install |

### Enable

| Setting | Value | Why |
|---------|-------|-----|
| VT-x | Enabled | Required |
| Above 4G Decoding | Enabled | **Required for RX 6600 XT** |
| Hyper-Threading | Enabled | i7-9700K |
| Execute Disable Bit | Enabled | Security |
| EHCI/XHCI Hand-off | Enabled | USB compatibility |
| OS Type | Windows 8.1/10 UEFI Mode | UEFI boot |
| DVMT Pre-Allocated | 64MB+ | iGPU stability |
| SATA Mode | AHCI | Required |
| **XMP** | **Profile 1** | **2666MHz for 64GB, 3000MHz for 32GB** |

---

## Tools You Need

| Tool | Purpose | Download |
|------|---------|----------|
| **OpenCode** | AI build assistant | https://opencode.ai |
| OpenCorePkg | Bootloader | [GitHub](https://github.com/acidanthera/OpenCorePkg/releases) |
| ProperTree | Config editor | [GitHub](https://github.com/corpnewt/ProperTree) |
| GenSMBIOS | Serial generator | [GitHub](https://github.com/corpnewt/GenSMBIOS) |
| Python 3 | Required | [python.org](https://python.org) |
| 16GB+ USB Drive | Installer | — |

---

## EFI Directory Structure

```
EFI_Z390/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── OpenCore.efi
    ├── config.plist
    ├── ACPI/
    │   ├── SSDT-AWAC.aml
    │   ├── SSDT-EC-USBX.aml
    │   ├── SSDT-PLUG.aml
    │   ├── SSDT-PMC.aml
    │   ├── SSDT-BRG0.aml
    │   ├── SSDT-SBUS-MCHC.aml
    │   └── SSDT-RHUB.aml          ← Critical for Bluetooth
    ├── Drivers/
    │   ├── OpenRuntime.efi
    │   ├── HfsPlus.efi
    │   ├── OpenCanopy.efi
    │   ├── AudioDxe.efi
    │   └── ResetNvramEntry.efi
    ├── Kexts/
    │   ├── USBPower.kext
    │   ├── Lilu.kext
    │   ├── VirtualSMC.kext
    │   ├── WhateverGreen.kext
    │   ├── AppleALC.kext
    │   ├── SMCProcessor.kext
    │   ├── SMCSuperIO.kext
    │   ├── IntelMausi.kext
    │   ├── NVMeFix.kext
    │   ├── RestrictEvents.kext
    │   ├── itlwm.kext
    │   ├── IntelBluetoothFirmware.kext
    │   ├── IntelBTPatcher.kext
    │   └── BlueToolFixup.kext
    ├── Tools/
    │   └── OpenShell.efi
    └── Resources/
```

> **Info:** 7 SSDTs + 14 Kexts + 5 Drivers

---

## Kexts Required

| Order | Kext | Version | Why |
|-------|------|---------|-----|
| 1 | USBPower.kext | 1.0 | USB power + port types (PRO WIFI) |
| 2 | Lilu.kext | 1.7.2 | Foundation |
| 3 | VirtualSMC.kext | 1.3.7 | SMC emulation — **required to boot** |
| 4 | WhateverGreen.kext | 1.7.0 | GPU patching |
| 5 | SMCProcessor.kext | 1.3.7 | CPU temp |
| 6 | SMCSuperIO.kext | 1.3.7 | Fan monitoring |
| 7 | IntelMausi.kext | 1.0.7 | Intel I219-V Ethernet |
| 8 | NVMeFix.kext | 1.1.3 | NVMe power mgmt |
| 9 | RestrictEvents.kext | 1.1.6 | OTA updates |
| 10 | AppleALC.kext | 1.9.7 | Audio (ALC1220, alcid=1) |
| 11 | itlwm.kext | 2.3.0 | Intel WiFi |
| 12 | IntelBluetoothFirmware.kext | 2.4.0 | BT firmware |
| 13 | IntelBTPatcher.kext | 2.4.0 | BT patching |
| 14 | BlueToolFixup.kext | 2.7.2 | BT stack fix |

---

## SSDTs Required

| SSDT | Purpose | When |
|------|---------|------|
| SSDT-AWAC.aml | RTC fix for 300-series | Pre-install |
| SSDT-EC-USBX.aml | Embedded controller + USB power | Pre-install |
| SSDT-PLUG.aml | XCPM CPU power management | Pre-install |
| SSDT-PMC.aml | NVRAM MMIO declaration | Pre-install |
| SSDT-BRG0.aml | PCI bridge configuration | Pre-install |
| SSDT-SBUS-MCHC.aml | SMBUS + MCHC device | Pre-install |
| **SSDT-RHUB.aml** | **Reset USB hub — exposes HS14 for BT** | **Post-install** |

> **Warning:** SSDT-RHUB is Critical — Gigabyte Z390 hides ports HS11-HS14 from macOS. The Intel 9560 BT controller is on HS14. Without SSDT-RHUB, Bluetooth will **never** appear in the system.

---

## Firmware Drivers

| Driver | Reason |
|--------|--------|
| `OpenRuntime.efi` | **Required** — NVRAM and memory management |
| `HfsPlus.efi` | **Required** — reads HFS+ volumes |
| `OpenCanopy.efi` | GUI boot picker |
| `AudioDxe.efi` | Boot chime |
| `ResetNvramEntry.efi` | NVRAM reset |

---

## Config.plist — Complete Reference

### Booter (Modern Z390)

| Quirk | Value | Why |
|-------|-------|------|
| AvoidRuntimeDefrag | YES | Fixes UEFI services |
| DevirtualiseMmio | YES | Memory fixes |
| EnableSafeModeSlide | YES | Safe mode |
| **EnableWriteUnprotector** | **YES** | **Required for Z390 with this firmware** |
| **ProtectUefiServices** | **YES** | **Required for Z390** |
| ProvideCustomSlide | YES | Slide variable |
| **RebuildAppleMemoryMap** | **NO** | **Must be NO with EWU=YES** |
| **SetupVirtualMap** | **YES** | **Gigabyte needs this — kernel panic without** |
| **SyncRuntimePermissions** | **NO** | **Must be NO with EWU=YES** |

### DeviceProperties — iGPU

```
PciRoot(0x0)/Pci(0x2,0x0)
AAPL,ig-platform-id = 0300913E
device-id           = 3E9B0000
enable-hdmi20       = 01000000
framebuffer-patch-enable = 01000000
framebuffer-stolenmem = 00003001
framebuffer-fbmem   = 00009000
framebuffer-unifiedmem = 000000C0
```

### Kernel Quirks

| Quirk | Value |
|-------|-------|
| AppleXcpmCfgLock | YES |
| DisableIoMapper | YES |
| DisableLinkeditJettison | YES |
| PanicNoKextDump | YES |
| PowerTimeoutKernelPanic | YES |
| ThirdPartyDrives | YES |
| XhciPortLimit | NO |

### NVRAM — 7C436110-AB2A-4BBB-A880-FE41995C9F82

**boot-args:**
```
agdpmod=pikera revpatch=sbvmm alcid=1 radpg=15
```

**csr-active-config:** `03080000` (Partial SIP — allows unrestricted FS, task-for-pid, kext signing)

**Bluetooth NVRAM (Post-Install):**
```
bluetoothExternalDongleFailed   = AA==
bluetoothInternalControllerInfo = AAAAAAAAAAAAAAAAAAA=
```

> **Info:** `csr-active-config` is `03080000` (not `00000000`) in the actual running EFI. This enables AppleALC while still allowing kext-signing bypass. Do not change this value.

**NVRAM Delete:**
```
bluetoothExternalDongleFailed
bluetoothInternalControllerInfo
boot-args
ForceDisplayRotationInEFI
```

### PlatformInfo

| Key | Value |
|-----|-------|
| SystemProductName | iMac19,1 |
| SystemSerialNumber | Generate with GenSMBIOS |
| MLB | Generate with GenSMBIOS |
| SystemUUID | Generate with GenSMBIOS |

**SMBIOS Evolution:** Macmini8,1 → iMac20,2 → **iMac19,1** (correct for 9th-gen i7 + dGPU)

---

## Installation Process

### Pre-Install

```bash
sudo /Applications/Install\ macOS\ Sequoia.app/Contents/Resources/createinstallmedia \
  --volume /Volumes/YourUSBDrive

diskutil mount diskXs1
cp -r ~/Desktop/EFI_Z390 /Volumes/EFI/EFI
```

### Install

1. Boot USB → "Install macOS Sequoia" in picker
2. Disk Utility → format WD Blue SN570 as APFS
3. Install (multiple reboots)

### If Stuck

| Symptom | Fix |
|---------|-----|
| `EXITBS:START` | Check booter quirks |
| `EB` hang | Try EnableWriteUnprotector=YES, RebuildAppleMemoryMap=NO |
| `gIO` errors | CSM enabled — disable in BIOS |
| Black screen | Verify `agdpmod=pikera` |
| `[PCI Configuration Begin]` | Above 4G Decoding not enabled |

---

## Post-Install — Audio

Realtek ALC1220 works **out of the box** with AppleALC + `alcid=1`. Full SIP. No hacks.

**If no audio:** Try `alcid=7`, `alcid=11`, or `alcid=13` in boot-args.

---

## Post-Install — WiFi (Intel 9560 CNVi)

Use **itlwm.kext v2.3.0** + **HeliPort.app v1.5.0** (AirportItlwm not available for Sequoia).

```bash
cp -r itlwm.kext /Volumes/EFI/EFI/OC/Kexts/
# Add to config.plist Kernel → Add
# Install HeliPort.app, create LaunchAgent for auto-start
```

Creates virtual Ethernet interface — HeliPort provides its own menu bar icon.

---

## Post-Install — Bluetooth (Intel 9560 CNVi)

### Problem 1: Hidden USB Port
**Fix:** SSDT-RHUB.aml (resets USB hub, exposes HS14)

### Problem 2: Empty Firmware Kext
**Fix:** Official IntelBluetoothFirmware v2.4.0 from OpenIntelWireless (~11.5MB). Add IntelBTPatcher + BlueToolFixup.

### Problem 3: Sequoia Initialization Bug
**Fix:** NVRAM expunges for `bluetoothExternalDongleFailed` and `bluetoothInternalControllerInfo` (see config.plist NVRAM section).

**Verification:**
```bash
system_profiler SPBluetoothDataType
# State: On, Chipset: THIRD_PARTY_DONGLE
```

---

## Post-Install — SMBIOS Refinement

**Final SMBIOS: iMac19,1** — correct for 9th-gen Core i7 + discrete AMD GPU.

| SMBIOS | CPU | Verdict |
|--------|-----|---------|
| Macmini8,1 | 8th-gen mobile | Wrong CPU detection |
| iMac20,2 | 10th-gen desktop | Close but wrong gen |
| **iMac19,1** | **9th-gen desktop** | **Correct** |

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Black screen, no picker | CSM enabled, or GPU cable |
| AppleIntelCFLGraphics panic | iGPU framebuffer — try `00009B3E` |
| Stuck at `EB` | EnableWriteUnprotector=YES, RebuildAppleMemoryMap=NO |
| No audio | Try `alcid=7`, `11`, or `13` |
| Ethernet not working | Needs IntelMausi (not RealtekRTL8111) |
| Bluetooth missing | SSDT-RHUB loaded? NVRAM BT entries present? |
| WiFi not showing | HeliPort.app running? itlwm.kext loaded? |
| **Sleep not working** | **Known Z390 limitation** |
| Boot hang after update | Reset NVRAM from picker |
| Black screen after Windows reboot | Missing `radpg=15` in boot-args |

---

## Current System State

- macOS Sequoia 15.7.7
- WiFi (itlwm 2.3.0 + HeliPort 1.5.0)
- Bluetooth (Intel 9560)
- Ethernet (IntelMausi 1.0.7)
- Audio (AppleALC 1.9.7, alcid=1)
- Graphics (RX 6600 XT, Metal 3)
- Dual displays (2560x1080 DP + 1366x768 HDMI)
- USB (all ports via SSDT-RHUB)
- NVMe TRIM
- Dual boot with Windows 11
- ExFAT shared storage
- **Sleep / Hibernation (known Z390 limitation)**

---

## Key Differences from H310 Build

| Aspect | H310 | Z390 (This Build) |
|--------|------|-------------------|
| **NVRAM** | Fake (SSDT-PMC) | **Native** |
| **CPU** | i5-8400 (6C/6T) | **i7-9700K (8C/8T)** |
| **RAM** | 32GB @ 2667MHz | **64GB @ 2666MHz / 32GB @ 3000MHz** |
| **Ethernet** | Realtek → RealtekRTL8111 | Intel I219-V → **IntelMausi** |
| **Audio** | ALC662 → AppleALC | **ALC1220 → AppleALC (alcid=1)** |
| **USB** | USBMap.kext | USBPower.kext + SSDT-RHUB |
| **WiFi/BT** | None (Ethernet only) | **Intel 9560 (full WiFi + BT)** |
| **Booter** | Legacy (EWU=YES) | Hybrid (EWU=YES, RAMap=NO) |
| **SSDTs** | 4 | **7** (+BRG0, SBUS-MCHC, RHUB) |
| **SMBIOS** | Macmini8,1 | **iMac19,1** |
| **Sleep** | Unknown | **Known Z390 limitation** |

---

## Download Links

| Resource | URL |
|----------|-----|
| **OpenCode** | https://opencode.ai |
| OpenCorePkg | https://github.com/acidanthera/OpenCorePkg/releases |
| Lilu | https://github.com/acidanthera/Lilu/releases |
| VirtualSMC | https://github.com/acidanthera/VirtualSMC/releases |
| WhateverGreen | https://github.com/acidanthera/WhateverGreen/releases |
| AppleALC | https://github.com/acidanthera/AppleALC/releases |
| IntelMausi | https://github.com/acidanthera/IntelMausi/releases |
| NVMeFix | https://github.com/acidanthera/NVMeFix/releases |
| RestrictEvents | https://github.com/acidanthera/RestrictEvents/releases |
| itlwm | https://github.com/OpenIntelWireless/itlwm/releases |
| IntelBluetoothFirmware | https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases |
| USBToolBox | https://github.com/USBToolBox/tool |
| ProperTree | https://github.com/corpnewt/ProperTree |
| GenSMBIOS | https://github.com/corpnewt/GenSMBIOS |

---

## Long-Term Maintenance

### Before Any macOS Update

1. `cp -r /Volumes/EFI/EFI ~/Desktop/EFI_BeforeUpdate`
2. Verify backup boots
3. Apply update
4. If boot fails → USB installer → restore backup

### Things You Must Never Change

- **SSDT-RHUB.aml** — BT disappears
- **NVRAM BT entries** — BT won't initialize
- **`agdpmod=pikera`** — RX 6600 XT black screen
- **`alcid=1`** — No audio
- **`radpg=15`** — Black screen after Windows reboot
- **Intel Bluetooth kexts** — All 3 needed
- **`SetupVirtualMap=YES`** — Gigabyte needs this
- **64GB RAM at 3000MHz** — Use 2666MHz

### Health Checks (Every 6 Months)

```bash
df -h /Volumes/EFI
smartctl -a /dev/disk0
kextstat | grep -i "intel\|blue\|applealc\|whatever\|virtual"
nvram -p | grep -i bluetooth
```

---

## Farewell — A Final Word

> *Hackintoshing has been an incredible ride — from the early days of tonymacx86 and Multibeast, through Clover, to OpenCore. This guide is my **final, finalized version**. I will no longer update guides, EFIs, or configs from this point on.*
>
> *macOS Sequoia will be my daily driver for the next 2-3 years, at which point I'll move to Apple Silicon. This Z390 build has been rock solid, and everything documented here reflects the actual running EFI on my machine.*
>
> *Thank you to the Hackintosh community for the knowledge, the tools, and the journey. It's been wonderful.*
>
> *— Ankit Patel, July 2026*

---

> *Built with [OpenCode](https://opencode.ai) — This entire build — from the first blank EFI to the last Bluetooth fix — was created with OpenCode. OpenCode handled hardware adaptation, kext selection, booter quirk tuning, audio fixes, WiFi/BT configuration, and every troubleshooting step. I never opened a config.plist file directly.*

---

*End of Document — Z390 Hackintosh Guide (macOS Sequoia 15.7.7)*
*Finalized: July 6, 2026*
*Built with: [OpenCode](https://opencode.ai)*
