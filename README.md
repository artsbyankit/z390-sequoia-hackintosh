# Z390 Hackintosh Guide — macOS Sequoia (Long-Term Stable Build)

> **System:** Gigabyte Z390 AORUS PRO WIFI + i7-9700K + RX 6600 XT
> **macOS:** Sequoia 15.8.2 (Build 24H232)
> **OpenCore:** 1.0.8 (RELEASE)
> **Status:** Finalized — stable for daily use

---

## Download the EFI

Two ready-to-use EFIs (also on the [Releases](https://github.com/artsbyankit/z390-sequoia-hackintosh/releases) page):

| Folder | Use it for | Difference |
| :--- | :--- | :--- |
| [`EFI-SSD-Stable/EFI`](EFI-SSD-Stable/EFI) | Daily use on the SSD | RELEASE builds, no logs |
| [`EFI-USB-Debug/EFI`](EFI-USB-Debug/EFI) | Installing / testing from a USB stick | DEBUG builds of OpenCore 1.0.8, Lilu, AppleALC and WhateverGreen; verbose boot (`-v keepsyms=1 debug=0x100 msgbuf=1048576 -liludbgall`); writes an `opencore-*.txt` log and a `SysReport` folder to the USB at every boot |

> **Warning:** `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM` in `config.plist` are **placeholders**. Generate your own iMac19,1 values with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and set ROM to your Ethernet MAC address.

Both EFIs were boot-tested on this machine on Sequoia 15.8.2 (with my own serials — the copies here differ only in the PlatformInfo placeholders). OpenCore 1.0.8 binaries are the unmodified official release builds; the only differences between the two EFIs are the debug settings above. Install from the **Debug** EFI on USB; once macOS boots fine, copy the **Stable** EFI to the SSD's EFI partition.

---

## Table of Contents

1. [Hardware Specifications](#hardware-specifications)
2. [The RAM Issue — 64GB Configuration](#the-ram-issue--64gb-configuration)
3. [Sleep & Hibernation](#sleep--hibernation)
4. [BIOS Settings (Gigabyte Z390 AORUS PRO WIFI)](#bios-settings-gigabyte-z390-aorus-pro-wifi)
5. [Tools You Need](#tools-you-need)
6. [EFI Directory Structure](#efi-directory-structure)
7. [Kexts Required](#kexts-required)
8. [SSDTs Required](#ssdts-required)
9. [Firmware Drivers](#firmware-drivers)
10. [Config.plist — Complete Reference](#configplist--complete-reference)
11. [Installation Process](#installation-process)
12. [Post-Install — Audio](#post-install--audio)
13. [Post-Install — WiFi (Intel 9560 CNVi)](#post-install--wifi-intel-9560-cnvi)
14. [Post-Install — Bluetooth (Intel 9560 CNVi)](#post-install--bluetooth-intel-9560-cnvi)
15. [Post-Install — SMBIOS Refinement](#post-install--smbios-refinement)
16. [Troubleshooting](#troubleshooting)
17. [Current System State](#current-system-state)
18. [Download Links](#download-links)
19. [Long-Term Maintenance](#long-term-maintenance)

---

## Why Sequoia Over Tahoe?

> **Personal Experience:** I've run both macOS Tahoe and Sequoia extensively on this build. Here's why Sequoia wins:

| Factor | Sequoia (15.8.2) | Tahoe (26.2) |
|--------|-----------------|---------------|
| **Snappiness** | Fast, responsive UI | Slower, icons lag |
| **Audio** | AppleALC (full SIP) | VoodooHDA + SIP hack |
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
| **RAM** | 64GB DDR4 (4x Corsair Vengeance LPX 16GB @ 3000MHz) | My setup only — see RAM Issue below |
| **NVMe (macOS)** | WD Blue SN570 1TB | TRIM enabled |
| **SATA SSD (Win11)** | SK hynix SC311 128GB | Dual boot |
| **SATA HDD** | WDC WD10JPVX 1TB (ExFAT) | Shared storage |
| **SATA HDD** | Seagate ST380211AS 80GB (ExFAT) | Shared storage |
| **Audio** | Realtek ALC1220-VB | AppleALC 1.9.8 + alcid=1 |
| **Ethernet** | Intel I219-V GbE LAN | IntelMausi 1.0.8 |
| **WiFi** | Intel Wireless-AC 9560 (CNVi) | itlwm 2.3.0 + HeliPort 1.5.0 |
| **Bluetooth** | Intel BT 5 (CNVi) — USB 0x8087,0x0AAA | IntelBluetoothFirmware 2.4.0 |
| **Display 1** | Acer XZ306CX (2560x1080 @ 200Hz DP) | |
| **Display 2** | LG E1941 (1366x768 @ 60Hz) | |

---

## The RAM Issue — 64GB Configuration

> **Note: This is a problem with my particular RAM, not with the build.** Most people using this EFI won't run into it.
>
> I bought the four 16GB Corsair Vengeance LPX sticks separately, at different times and prices. The model number is the same on all of them, but the memory chips inside are from different manufacturers (some Samsung, some Hynix). With **2 sticks (32GB)**, XMP runs at 3000MHz with no problems. With **all 4 sticks (64GB)**, XMP isn't stable, so I lock the speed at 2666MHz. Honestly, buying mismatched sticks was my own mistake. I haven't solved it in the BIOS yet.
>
> **If your RAM is one matched kit (all sticks bought together), turn on XMP first. It will most likely work.** The details below are kept for anyone who ends up with mixed sticks like mine.

> **On my build: XMP works with 2 sticks, but not with all 4**

| Configuration | Memory chips | Max Stable Speed | Works? |
|-------------|---------|-----------------|--------|
| **32GB (2x16GB)** | Same manufacturer | **3000MHz** | Full XMP speed, no issues |
| **64GB (4x16GB)** | Mixed Samsung + Hynix | **2666MHz** | XMP unstable, locked to 2666MHz |

### Why My 64GB Is Limited to 2666MHz

- **Intel's official rating for the i7-9700K is DDR4-2666.** It supports up to 128GB of RAM, but 2666MHz is the speed Intel guarantees. Anything faster, including XMP 3000MHz, is technically overclocking the memory. See the [Intel spec page for the i7-9700K](https://www.intel.com/content/www/us/en/products/sku/186604/intel-core-i79700k-processor-12m-cache-up-to-4-90-ghz/specifications.html) (Memory Specifications: Max Memory Size 128 GB, Memory Types DDR4-2666).
- **Four sticks are harder to run fast than two.** With all 4 slots filled, the CPU's memory controller has twice the load, so speeds above 2666MHz are less likely to be stable.
- **My mixed Samsung and Hynix chips make it worse.** Even under the same Corsair model number, the sticks behave differently, which is probably why XMP fails with all 4 on my machine. Two of my sticks together run 3000MHz without problems.
- **What this means for you:** with a matched 4x16GB kit (bought together, same chips in every stick), you have a much better chance of running 64GB with XMP. If it isn't stable, 2666MHz is still Intel's official speed, so you lose nothing compared with the spec.

### The Fix for 64GB (mixed sticks)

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

## Sleep & Hibernation

> **Keep sleep and hibernation off on this build.** Let only the display sleep.

| Feature | Status |
|---------|--------|
| Display sleep | Works |
| Sleep (Apple menu → Sleep, or idle timer) | **Unreliable — can crash on wake** |
| Hibernation (mode 3/25) | **Not supported — keep it off** |

### What Happens

On Sequoia 15.8.2, one 30-second sleep woke up fine, but the first overnight sleep ended in a kernel panic about 13 seconds after wake:

```
FATAL ERROR: PSP BL @AmdRadeonController.cpp
Failure during wake: PEG0() : Some drivers failed to handle setPowerState
```

The RX 6600 XT (in slot PEG0) did not start up again after sleep. The exact trigger isn't confirmed.

### Turn Sleep Off

```bash
sudo pmset -a sleep 0 disablesleep 1 hibernatemode 0 standby 0 powernap 0
sudo pmset -a displaysleep 10    # screen off after 10 minutes
```

`disablesleep 1` also blocks Apple menu → Sleep. To undo it, run `sudo pmset -a disablesleep 0 sleep 10`.

When you're away, lock the screen or shut down. OpenCore is also set to `HibernateMode = None`.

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
| OpenCorePkg | Bootloader | [GitHub](https://github.com/acidanthera/OpenCorePkg/releases) |
| ProperTree | Config editor | [GitHub](https://github.com/corpnewt/ProperTree) |
| GenSMBIOS | Serial generator | [GitHub](https://github.com/corpnewt/GenSMBIOS) |
| Python 3 | Required | [python.org](https://python.org) |
| 16GB+ USB Drive | Installer | — |

---

## EFI Directory Structure

```
EFI/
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
| 1 | USBPower.kext | 1.1 | USB port map (PRO WIFI) |
| 2 | Lilu.kext | 1.7.2 | Foundation |
| 3 | VirtualSMC.kext | 1.3.8 | SMC emulation — **required to boot** |
| 4 | WhateverGreen.kext | 1.7.1 | GPU patching |
| 5 | SMCProcessor.kext | 1.3.8 | CPU temp |
| 6 | SMCSuperIO.kext | 1.3.8 | Fan monitoring |
| 7 | IntelMausi.kext | 1.0.8 | Intel I219-V Ethernet |
| 8 | NVMeFix.kext | 1.1.3 | NVMe power mgmt |
| 9 | RestrictEvents.kext | 1.1.6 | OTA updates |
| 10 | AppleALC.kext | 1.9.8 | Audio (ALC1220, alcid=1) |
| 11 | itlwm.kext | 2.3.0 | Intel WiFi |
| 12 | IntelBluetoothFirmware.kext | 2.4.0 | BT firmware |
| 13 | IntelBTPatcher.kext | 2.4.0 | BT patching |
| 14 | BlueToolFixup.kext | 2.7.2 | BT stack fix |

> **USB map (USBPower.kext 1.1):** macOS allows 15 USB ports per controller, so the map keeps the ones that matter on this board:
>
> | Sockets | Ports | Speed |
> |---------|-------|-------|
> | 5 blue/red sockets on the back | HS03/04/05/07/08 + SS03/04/05/07/08 | USB 3 |
> | 4 black sockets on the back (internal hub) | HS13 | USB 2 |
> | 2 front-panel sockets | HS09, HS10 | USB 2 only |
> | Back Type-C | SS06 | USB 3 devices only — not verified |
> | Intel Bluetooth | HS14 (internal) | — |
>
> Left out: the internal USB 2 header hub (HS11) and the RGB Fusion controller (HS12) — neither does anything in macOS, and both still work in Windows — plus the front Type-C header. The map matches both `iMac19,1` and `Macmini8,1`. The USB 2 ports were found by plugging a device into every socket; the USB 3 ports are paired by Intel's usual numbering (HSnn ↔ SSnn). If a socket misbehaves, remap with [USBToolBox](https://github.com/USBToolBox/tool).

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
device-id           = 9B3E0000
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
csr-active-config
prev-lang:kbd
ForceDisplayRotationInEFI
```

### PlatformInfo

| Key | Value |
|-----|-------|
| SystemProductName | iMac19,1 |
| SystemSerialNumber | Generate with GenSMBIOS |
| MLB | Generate with GenSMBIOS |
| SystemUUID | Generate with GenSMBIOS |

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

**Start HeliPort at login** — save this as `~/Library/LaunchAgents/com.openintelwireless.heliport.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>com.openintelwireless.heliport</string>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/bin/open</string>
		<string>-g</string>
		<string>-a</string>
		<string>/Applications/HeliPort.app</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

Then load it once (it runs automatically at every login after that):

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.openintelwireless.heliport.plist
```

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

> **Note:** The EFIs in this repo ship with iMac19,1. `Macmini8,1` also boots fine on this build (I run it on my own machine because I prefer "Mac mini" in About This Mac) — if you use it, set `PlatformInfo → Generic → ProcessorType` to `1801` so the CPU shows correctly, and generate a Macmini8,1 serial. iMac19,1 remains the better hardware match (Intel iGPU for compute + AMD GPU for display).

### Optional: Custom CPU Name in About This Mac

This is **cosmetic only**. It changes the text macOS shows, not the real clock speed, so you can write anything you like. The EFIs in this repo don't set it. `RestrictEvents.kext` (already included) does the work.

In `config.plist`:

| Where | Change |
|-------|--------|
| NVRAM → Add → `7C436110-AB2A-4BBB-A880-FE41995C9F82` → `boot-args` | Replace `revpatch=sbvmm` with `revpatch=sbvmm,cpuname revcpu=1` |
| NVRAM → Add → `4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102` | Add `revcpuname` (String), e.g. `Intel Core i7-9700K @ 5.0 GHz` (max 48 characters) |
| NVRAM → Delete → `4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102` | Add `revcpuname`, so later name changes take effect |
| PlatformInfo → Generic → `ProcessorType` | `3841` (needed on 8-core CPUs) |

Reboot to see it. macOS still reports the processor speed separately as the base clock (3.6 GHz on the i7-9700K).

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Black screen, no picker | CSM enabled, or GPU cable |
| AppleIntelCFLGraphics panic | iGPU framebuffer — try `00009B3E` |
| Stuck at `EB` | EnableWriteUnprotector=YES, RebuildAppleMemoryMap=NO |
| No audio | Try `alcid=7`, `11`, or `13` |
| Ethernet not working | Check IntelMausi.kext is loaded (`kextstat \| grep Mausi`) |
| Bluetooth missing | SSDT-RHUB loaded? NVRAM BT entries present? |
| WiFi not showing | HeliPort.app running? itlwm.kext loaded? |
| Crash or black screen after sleep (`PSP BL` panic) | Keep sleep off (see [Sleep & Hibernation](#sleep--hibernation)) |
| Boot hang after update | Reset NVRAM from picker |
| Black screen after Windows reboot | Missing `radpg=15` in boot-args |

---

## Current System State

- macOS Sequoia 15.8.2
- WiFi (itlwm 2.3.0 + HeliPort 1.5.0)
- Bluetooth (Intel 9560)
- Ethernet (IntelMausi 1.0.8)
- Audio (AppleALC 1.9.8, alcid=1)
- Graphics (RX 6600 XT, Metal 3)
- Dual displays (2560x1080 DP + 1366x768 HDMI)
- USB (15-port map, USB 3 on the back sockets — see Kexts)
- NVMe TRIM
- Dual boot with Windows 11
- ExFAT shared storage
- Display sleep only — system sleep and hibernation are turned off (RX 6600 XT can crash on wake)

---

## Download Links

| Resource | URL |
|----------|-----|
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
- **64GB RAM at 3000MHz** — Use 2666MHz (my mixed Samsung/Hynix sticks only; matched kits can use XMP)

### Health Checks (Every 6 Months)

```bash
df -h /Volumes/EFI
smartctl -a /dev/disk0
kextstat | grep -i "intel\|blue\|applealc\|whatever\|virtual"
nvram -p | grep -i bluetooth
```
