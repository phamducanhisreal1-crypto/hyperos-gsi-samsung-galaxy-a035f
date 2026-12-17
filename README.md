Hi! Welcome to 
# HyperOS GSI for Samsung Galaxy A03 (unofficial)

![Device](https://img.shields.io/badge/device-Samsung%20Galaxy%20A03-blue)
![Model](https://img.shields.io/badge/model-SM--A035F-blue)
![Platform](https://img.shields.io/badge/platform-Unisoc%20T606-purple)
![Android](https://img.shields.io/badge/Android-14-green)
![HyperOS](https://img.shields.io/badge/HyperOS-1.x-orange)
![Status](https://img.shields.io/badge/status-unofficial-yellow)
![Original Project](https://img.shields.io/badge/Project_status-stopped-red)



A long-running compatibility, reverse-engineering and porting project focused on
running **Xiaomi HyperOS 1 (Android 14)** on the **Samsung Galaxy A03
(SM-A035F / UMS9230)**.

The project started as a simple GSI boot attempt and evolved into a full
userspace compatibility effort involving framework patching, vendor/HAL
compatibility, Binder/service shims, camera integration, Xiaomi Account
compatibility and the MIUI Theme system.

> **This is a unoffcial build.**
> It is not an official Xiaomi or Samsung build.

---

## Device

| Component | Value |
|---|---|
| Device | Samsung Galaxy A03 |
| Model | SM-A035F |
| SoC | Unisoc UMS9230 / T606 / T7200 |
| Vendor base | Samsung Android 11 |
| Kernel | Linux 4.14.x |
| Target | HyperOS 1 / Android 14 |
| ROM type | GSI / cross-platform port |

---

# Project Goals

The primary goal is not simply to make HyperOS boot.

The goal is to make HyperOS behave like a usable daily Android system on
hardware it was never designed for.

Current work includes:

- Boot and init compatibility
- HyperOS framework compatibility
- Android 14 userspace on a legacy Android 11 vendor
- Camera HAL compatibility
- Xiaomi Account compatibility
- ThemeManager compatibility
- Local `.mtz` theme support (but not work well)
- Xiaomi-specific service dependency removal
- Runtime binary and Smali patching
- Reproducible image generation

---

# Why HyperOS is difficult on the A03

The Galaxy A03 and the HyperOS source device have fundamentally different
platform assumptions.

HyperOS was designed around a newer Xiaomi/MediaTek environment while the
A03 uses:

- Unisoc hardware
- a legacy 4.14 kernel
- Samsung Android 11 vendor components
- HIDL-based vendor interfaces
- different hardware services
- different device-specific framework assumptions

As a result, HyperOS may boot successfully but still expect Xiaomi- or
MediaTek-specific services that do not exist on the A03.

The project therefore uses a **first-failure / minimal-patch methodology**:

# ~~Edited: Accidently found an unwanted bug in every ThemeManager Patch: cannot click "Wallpaper & Personalization" in Settings, will fix it later.~~ Fixed it on ver T1.11! 


```
Boot
  ↓
observe
  ↓
identify first fatal event
  ↓
reverse engineer
  ↓
patch only the broken dependency
  ↓
runtime test
  ↓
preserve baseline
````

---

# Milestone History

## T1.15 — Added W111 setting. Found an unwanted problem
Stable W111 setting from treblesetting source.
RIL,ims problem still in investigation


## Experimental

* Online Xiaomi Theme Store
* Full local `.mtz` integration
* Persistent custom-theme packaging
* Additional Xiaomi services
* W111 setting
## Not a Goal Yet

* Full Xiaomi vendor stack
* Complete Xiaomi hardware parity
* Production OTA compatibility
* Official Samsung / Xiaomi certification

## RIL & IMS Compatibility

One of the major remaining compatibility challenges is the mismatch between HyperOS telephony components and the Samsung/Unisoc radio stack.

### Observed Issues

Logs  show several issues:

- Samsung RIL Daemon v5.0 is detected.
- Android Telephony encounters `RadioConfigProxy` service lookup failures.
- HyperOS IMS_RILA cannot obtain the expected Radio HAL proxies.
- MediaTek-specific radio interfaces (`IMtkRadio` HIDL V2.0/V3.0) are unavailable on the Unisoc platform.
- IMS configuration reports `defaultSupportVolte = false`.
- Carrier configuration is not fully loaded during IMS initialization.

### Current Investigation

The project is investigating how to preserve the existing Samsung/Unisoc RIL implementation while adapting or replacing incompatible MediaTek-specific IMS dependencies.

The goal is to achieve compatibility with the device's native radio stack without introducing unnecessary vendor modifications.

### Important Notes

- RIL and IMS are separate but interdependent components.
- Missing MediaTek-specific services do not necessarily mean the underlying modem or Samsung RIL is non-functional.
- VoLTE functionality has not yet been confirmed.

This area remains under investigation.

---

# Repository Structure

A future source layout may look like:

```text
.
├── patches/
│   ├── framework/
│   ├── camera/
│   ├── account/
│   └── themes/
├── images/
├── forensic/
│   ├── logs/
│   ├── disassembly/
│   └── reports/
├── scripts/
├── tools/
└── README.md
```

---

# Credits

This project builds on work from:
* MysticGSI on Sourceforge.net
* Android Open Source Project
* Samsung Open Source releases
* Xiaomi HyperOS / MIUI components
* Android community reverse-engineering tools
* GSI / Treble community
* w111user(github)
* the developers and maintainers whose device trees, kernels and tools made
  cross-device experimentation possible

Special thanks to everyone involved in reverse-engineering, testing and
debugging this port.

---

## Licensing

This project contains modified third-party Android components.

Original scripts, patches and documentation created specifically for
this project may be used under the MIT License where stated.

Samsung firmware, MysticGSI-derived system files, AOSP components,
Linux kernel components, Xiaomi/HyperOS/MIUI components and other
third-party materials remain subject to their original licenses and
copyrights.

---
# Disclaimer

This is an independent community project.

**HyperOS**, **MIUI**, **Samsung**, **Galaxy**, **Xiaomi**, and related names
are trademarks of their respective owners.

This project is intended for research, development and interoperability
testing.

Flashing modified system software can brick a device or cause data loss.
Always keep a known-good stock firmware and recovery path available.

---

# Project Philosophy

> Make it boot.
>
> Then make it work.
>
> Then find out why it didn't work in the first place.
