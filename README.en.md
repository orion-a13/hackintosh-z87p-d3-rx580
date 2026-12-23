# Hackintosh on Gigabyte Z87P-D3 + Xeon E3-1231 v3 + RX580 8GB

![Board](https://img.shields.io/badge/Board-Gigabyte%20Z87P--D3-blue)
![CPU](https://img.shields.io/badge/CPU-Xeon%20E3--1231%20v3-informational)
![GPU](https://img.shields.io/badge/GPU-RX%20580%208GB-red)
![macOS](https://img.shields.io/badge/macOS-14.8.9%20Sonoma-success)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-orange)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacPro7%2C1-purple)

> 中文完整版：[README.md](README.md) · 避坑案例库：[docs/避坑案例库.md](docs/避坑案例库.md) (Chinese)

A 2014-era Haswell desktop (Z87 / DDR3 / no iGPU) running macOS with OpenCore. This repo records exactly what works, what does not, and where this upgrade path ends.

Everything here is verified on real hardware. Default system: **macOS 14.8.9 Sonoma (23J631)**, bootloader **OpenCore 1.0.8**, SMBIOS **MacPro7,1**.

---

## Hardware

| Part | Model | Notes |
|---|---|---|
| CPU | Intel Xeon E3-1231 v3 (Haswell, 4C/8T, **no iGPU**) | All display output must come from the dGPU |
| Motherboard | Gigabyte GA-Z87P-D3 (BIOS F8) | Needs SSDT-PLUG / SSDT-EC-USBX / SSDT-SBUS-MCHC |
| GPU | AMD Radeon RX580 8GB (Polaris 20, 2304SP, `1002:67DF`) | Native, driver-free |
| RAM | 16GB DDR3-1600 | Tight for Tahoe |
| Audio | Realtek ALC887 | Sonoma: AppleALC + `alcid=5` |
| Ethernet | Realtek RTL8111 | RealtekRTL8111.kext |
| Disks | Samsung PM871 128G (macOS) + 128G SSD (Win10) + WD 1TB (data/clone) | One ESP per OS |

---

## TL;DR

| Question | Answer |
|---|---|
| Highest macOS this hardware can run? | **macOS 26 Tahoe — that's the end** |
| Can it run macOS 27? | **No.** 27 is ARM64-only; there is no x86 kernel to boot |
| Most stable version today? | **14.8.9 Sonoma**, fully working |
| Biggest cost of upgrading to 26? | **Onboard ALC887 audio stops working** (AppleHDA removed) |
| Biggest trap when upgrading? | **WhateverGreen must be removed**, or boot hangs / panics |
| Apple Intelligence? | **No**, it requires a Neural Engine |

---

## Working state

| Item | State |
|---|---|
| System | ✅ Sonoma 14.8.9, stable daily driver, no panics |
| GPU | ✅ RX580 8G, Metal 2, native |
| Ethernet | ✅ RTL8111 with RealtekRTL8111.kext |
| Audio | ✅ ALC887 with AppleALC + `alcid=5` |
| USB | ✅ 12 ports usable (no port-map kext) |
| Sleep | ⚠️ Imperfect — typical for Z87; disable auto-sleep |
| Wi-Fi / Bluetooth | ❌ Not present (USB RTL8188GU has no macOS driver) |

---

## OpenCore setup

| Setting | Value |
|---|---|
| OpenCore | 1.0.8 (RELEASE) |
| SMBIOS | MacPro7,1 |
| ScanPolicy | `0` |
| boot-args | `-v keepsyms=1 alcid=5` |
| ExposeSensitiveData | `2` (bit `0x04` off, or the OC version is printed in the boot picker) |
| HideAuxiliary | `true` |

Kexts: Lilu 1.7.2, VirtualSMC 1.3.8 (+ SMCProcessor / SMCSuperIO), WhateverGreen 1.7.1, AppleALC 1.9.8, RealtekRTL8111 2.4.2, RestrictEvents 1.1.6 — plus SSDT-PLUG / SSDT-EC-USBX / SSDT-SBUS-MCHC.

A sanitized template is in [`EFI/config-template.plist`](EFI/config-template.plist). **It will not boot as-is** — SMBIOS serials, UUID and MLB are placeholders; generate your own.

---

## BIOS checklist (do not load defaults)

CSM **off** · Fast Boot **off** · XHCI Hand-off **on** · Above 4G Decoding **on** (required for RX580) · Secure Boot **off** · Resizable BAR **off** · VT-d **off**

---

## Top pitfalls (full list in the Chinese case library)

| Symptom | Cause / fix |
|---|---|
| Black borders around HDMI picture | TV underscan timings: set monitor to PC mode, force display detection with Option, then `agdpmod=pikera` or BetterDisplay |
| Link up, IP assigned, but gateway unreachable | Separate "driver not attached" from "broken routing"; Intel NICs may need `-e1000=0`, RTL8111 needs a single correct kext |
| No audio after installing | Try `alcid=N` values; on macOS 26+ AppleHDA is gone, so AppleALC alone cannot work — use USB audio |
| Old NVIDIA card | No driver past macOS 10.13; with no iGPU you must use a natively supported AMD card |
| Windows clock 8h off | Windows and macOS interpret RTC differently — fix **one** side only |
| Partitions misbehave after switching OS | Disable Windows Fast Startup and hibernation |
| Dual-boot EFI layout | One ESP per OS; CCC does **not** back up the ESP — copy it manually |
| iPhone Mirroring | Requires T2 or Apple Silicon; impossible on Intel |

---

## Version ceiling

| macOS | Supported here | Note |
|---|---|---|
| 14 Sonoma | ✅ | Running now; security updates end ~Nov 2026 |
| 15 Sequoia | ✅ | Installable, no real gain |
| 26 Tahoe | ✅ with 3 changes | **Last Intel release**, updates until ~2028 |
| 27 Golden Gate | ❌ | ARM64 only; "Stela" / "NullMoth" translations are experimental and unusable for daily use |

Upgrading to Tahoe requires: delete `WhateverGreen.kext`, delete `AppleALC.kext`, drop `alcid=5` from boot-args. Step-by-step checklist (Chinese): [`docs/升级到Tahoe-分步清单.md`](docs/升级到Tahoe-分步清单.md).

---

## Backup, or you will lose the machine

1. Copy the whole EFI to a second disk / USB stick (this is the only thing that saves you);
2. Keep a bootable clone (Carbon Copy Cloner) on another disk;
3. File-level backup for personal data.

If macOS breaks: boot the OC picker, press Space, choose Recovery or the clone. If Windows breaks: boot `bootmgfw.efi` directly from the BIOS boot menu, bypassing OpenCore.

---

## Disclaimer

Personal, hardware-specific notes. Different boards/BIOS revisions can behave differently. Back up before changing anything. Sanitized configs contain no real serials by design.

## License

Docs: MIT. Config template: use at your own risk, no warranty.
