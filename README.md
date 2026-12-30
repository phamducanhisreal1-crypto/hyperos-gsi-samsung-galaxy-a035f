Hi! Welcome to 
# HyperOS GSI for Samsung Galaxy A03 (unofficial)
**The A03 almost 5 year old,anyways,Happy New Year 2027**

![Device](https://img.shields.io/badge/device-Samsung%20Galaxy%20A03-blue)
![Model](https://img.shields.io/badge/model-SM--A035F-blue)
![Platform](https://img.shields.io/badge/platform-Unisoc%20T606-purple)
![Android](https://img.shields.io/badge/Android-14-green)
![HyperOS](https://img.shields.io/badge/HyperOS-1.x-orange)
![Status](https://img.shields.io/badge/status-unofficial-yellow)
![Original Project](https://img.shields.io/badge/Original_Project_status-stopped-red)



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
# This rom base on MythicGSI HyperOS 1 Android 14 Redmi K70E
## T1.5 — Initial HyperOS 1 Boot Compatibility
The first usable HyperOS 1 baseline required several isolated framework fixes.

MiuiLightsService
Samsung's A03 does not expose the Xiaomi notification light expected by HyperOS.

The original framework dereferenced a missing light object during startup, causing a NullPointerException.

A null-safe fallback was added to miui-services.jar.

File Descriptor Allowlist
HyperOS keeps framework resources under paths that differ from the AOSP allowlist assumptions.

The affected libandroid_runtime.so logic was patched so valid framework resources could remain open during the Zygote lifecycle.

After these fixes, HyperOS 1 was able to reach the graphical environment.

## T1.6 — Camera Compatibility
The Pixel Camera mod application was used as a neutral test client.

The camera initially required approximately 30 seconds to initialize.

The camera itself was functional, including:

rear camera
flash / torch
camera provider
camera HAL
The delay was traced to a Xiaomi-specific MediaTek ATMs service lookup:

CameraImpl
    ↓
adjCameraPriority()
    ↓
vendor.mediatek.hardware.camera.atms.IATMs/default
    ↓
service does not exist on UMS9230
    ↓
repeated timeout
    ↓
~30 second delay
The compatibility patch makes the affected priority-management path return without waiting for the unavailable service.

Runtime result:

Before: ~29–30 s
After:  ~0.5 s
The camera HAL itself remained untouched.

## T1.7 — Xiaomi Account Compatibility
Mi Account login initially stalled during authentication.

The root cause was another Xiaomi-specific hardware dependency:

MIUIXiaomiAccount
    ↓
Xiaomi Passport
    ↓
MTD hardware service lookup
    ↓
service does not exist on Galaxy A03
    ↓
repeated wait
    ↓
"Checking password..."
The affected compatibility path was changed so the missing hardware service does not block authentication.

Additional compatibility work included:

account authenticator integration
Google sign-in bridge
FindDevice Android 14 receiver compatibility
The objective was to preserve the normal Xiaomi authentication flow instead of faking successful authentication.

## T1.8 — ThemeManager Stability
The Themes / Wallpaper & Personalization UI initially crashed because of incompatible assumptions in the ThemeManager activity stack.

Null-safe compatibility changes were introduced in the relevant ThemeManager Smali classes.

After the fix:

Settings
  ↓
Wallpaper & Personalization
  ↓
Themes
  ↓
Theme list
could be opened without the original crash.

A separate issue then became visible:

ThemeDetailActivity
    ↓
Xiaomi Theme API
    ↓
empty / rejected response
    ↓
"Can't load themes."
This was treated as a separate online-theme problem rather than mixing it with the original crash fix.

Local .mtz Theme Support
HyperOS ThemeManager supports local theme import, but custom .mtz files are subject to Xiaomi's theme validation system.

The tested flow is:

.mtz
  ↓
ThemeManager import
  ↓
theme assets
  ↓
/data/system/theme/
  ↓
theme validation
  ↓
SystemUI / Launcher reload
The custom theme used during development was successfully unpacked and its assets were applied to the system.

The project also investigated Xiaomi's local theme rights / validation layer, which checks theme asset hashes against the installed rights database.

## T1.10 / Theme Forensics
The theme stack was reverse engineered down to:

ThemeManager APK
ThemeManager Smali
local theme database
theme metadata
.mrm metadata
.mrc content
preview assets
/data/system/theme/
miui.drm.DrmManager
theme validation tasks
This work allows local themes to be treated as a normal compatibility problem instead of depending entirely on Xiaomi's online Theme Store.

But why I still upload and recommended T1.11 before T1.12->later release? Cuz the theme patching (T1.8-T1.10) have a bug that cannot open theme (and Wallpaper & Personalization) apps through setting and else. T1.11 fixed it correctly.
## T1.12 — Generic AOSP RIL Compatibility
T1.12 was the first successful attempt to make HyperOS use the standard Android radio stack provided by the Samsung/Unisoc platform instead of the missing MediaTek-specific radio services.

Original failure
MtkTeleService
    ↓
MtkRIL / MtkRadioExProxy
    ↓
vendor.mediatek.hardware.radio
    ↓
NoSuchElementException
The A03 does not provide the MediaTek radio service expected by HyperOS.

Patch
The first live solution made:

com.android.internal.telephony.TelephonyComponentFactory
    └── injectTheComponentFactory(XmlResourceParser)
            ↓
        return-void
This disabled HyperOS' MTK component-factory injection and allowed the existing generic AOSP RIL in telephony-common.jar to initialize.

The generic RIL successfully connected to:

android.hardware.radio@1.5::IRadio/slot1
Result
Verified on the live device:

PhoneFactory initialization
Generic RIL initialization
setResponseFunctions
SIM detection
LTE registration
signal reporting
Samsung/Unisoc RIL communication
The original MtkRadioExProxy / MediaTek HAL failure path was eliminated.

Limitation
Disabling the whole component-factory injection introduced a second problem: HyperOS-specific code expected MtkUiccController, while the framework now created the generic AOSP UiccController.

This became the basis for T1.13.

## T1.13 — Hybrid MTK Components + Generic AOSP RIL
T1.13 refined T1.12 instead of replacing the whole telephony architecture.

Problem
With T1.12, HyperOS components such as:

MtkPhoneInterfaceManagerEx
MtkTelephonyManagerEx
TelecomAccountRegistry
could receive the generic:

UiccController
instead of the expected:

MtkUiccController
This caused a runtime:

ClassCastException
UiccController cannot be cast to MtkUiccController
which made com.android.phone restart and caused Settings → Mobile Networks to crash.

Architecture
T1.13 restores the MediaTek component factory, but changes only the RIL creation path:

MtkTelephonyComponentFactory
    ├── MtkUiccController
    ├── MTK SIM / phonebook components
    ├── other HyperOS-required MTK components
    │
    └── makeRil()
            ↓
        Generic AOSP RIL
            ↓
        android.hardware.radio@1.5
            ↓
        Samsung / Unisoc rild
The important design change is:

Preserve MTK framework components that HyperOS still depends on, while replacing only the hardware-incompatible MTK RIL client.

Result
T1.13 restored:

stable com.android.phone
MtkUiccController
SIM-related framework functionality
Settings → Mobile Networks
LTE registration
generic AOSP RIL operation
This became the hybrid telephony architecture used for the next milestone.

## T1.14 — SIM Power-State Compatibility / Voice Call Fix
After T1.13, the telephony framework and Mobile Networks UI were stable, but normal outgoing calls still failed.

The Dialer displayed:

Mobile network not available
Root Cause
The call was failing before it reached the RIL.

HyperOS TelecomAccountRegistry relies on:

MtkTelephonyManagerEx.getSimOnOffState()
and expects the MTK SIM power-state value:

SIM_POWER_STATE_SIM_ON = 0x0B
The compatibility path was returning:

0x01
instead.

Because the expected value did not match, the real SIM PhoneAccount was not registered correctly. The call therefore fell back to:

subId = -1
phone_id = -1
Phone = null
and failed before RIL.dial().

Patch
Only the return constant of:

com.mediatek.telephony.MtkTelephonyManagerEx
    └── getSimOnOffState(int)
was changed:

- const/4 v0, 0x1
+ const/16 v0, 0xb
  return v0
No change was made to:

Generic RIL
Radio HAL
vendor RIL
modem firmware
kernel
telephony APK signatures
Result
The SIM PhoneAccount could be registered using the value expected by the HyperOS telephony layer, allowing the normal call path to continue through:

PhoneAccount
    ↓
GsmCdmaPhone
    ↓
GsmCdmaCallTracker
    ↓
RIL.dial()
    ↓
android.hardware.radio@1.5
T1.14 therefore completed the transition from:

HyperOS MTK RIL
to a hybrid:

HyperOS MTK framework components
            +
Generic AOSP RIL
            +
Samsung / Unisoc radio HAL
## T1.14.1 — Xiaomi Account Full Integration
T1.14.1 is the Xiaomi Account integration release built directly on the verified T1.14 telephony baseline.

The release keeps the T1.14 hybrid telephony architecture intact while adding the cumulative Xiaomi Account compatibility fixes and the scoped AccountManager trust hook required for HyperOS Settings integration.

Base
Base image: T1.14_SYSTEM_CAMERA_MIACCOUNT_THEME_RIL_VOICE_FIXED.img
T1.14 remains the only system-image baseline for this release.
No T1.14 telephony components are replaced or downgraded.
Preserved Telephony
The following T1.14 components were verified byte-for-byte identical after the merge:

system/framework/telephony-common.jar
system_ext/framework/mediatek-telephony-base.jar
system_ext/framework/mediatek-telephony-common.jar
Generic AOSP RIL routing
Samsung / Unisoc Radio HAL integration
T1.14 SIM power-state compatibility
Voice-call / SMS compatibility
The Xiaomi Account integration does not modify the T1.14 telephony stack.

Xiaomi Account Compatibility
T1.14.1 includes the cumulative Xiaomi Account compatibility work required to run the original Xiaomi Account application on the Galaxy A03.

CloudID fallback
The Xiaomi Cloud provider com.xiaomi.cloud.cloudidprovider is unavailable on the GSI.

The affected ContentResolver.call() path is caught and the original Android-ID fallback is used instead.

Intent.getMiuiFlags() compatibility
Xiaomi Account expects the MIUI-specific Intent.getMiuiFlags() API, which is not available in the generic AOSP framework used by the A03.

The missing API is handled through a local compatibility path while preserving the normal Intent flow.

IS_PRIVATE_WATER_MARKER compatibility
The Xiaomi Account code references:

miui.os.Build.IS_PRIVATE_WATER_MARKER

This field is unavailable on the target framework.

The compatibility path uses the verified default false behavior.

MIUI permission declaration compatibility
The MIUI permission declaration activity may return resultCode = -2 on the GSI.

The Xiaomi Account flow now follows the existing continuation path instead of aborting with IllegalStateException("no permission").

Subscriber ID / SIM compatibility
Restricted subscriber identifier access can raise SecurityException on the A03.

The Xiaomi Account SIM helper now follows its existing null / optional path when the identifier cannot be accessed.

Xiaomi MTD service deadlock
The proprietary:

vendor.xiaomi.hardware.mtdservice

is not available on the A03.

The original Xiaomi Account implementation could wait indefinitely for this service, leaving the login screen stuck at:

Checking password...

The compatibility path returns immediately when the service is unavailable, allowing the normal Xiaomi Passport HTTPS authentication flow to proceed.

Find Device fallback
The target GSI does not provide the Xiaomi Find Device service:

com.xiaomi.finddevice/.v2.FindDeviceStatusManagerService

The Xiaomi Account Find Device query now treats the missing service as unavailable instead of terminating the Account Settings activity.

The resulting UI can display Find Device as unavailable / Off while keeping the Account Settings activity stable.

AccountManager Integration
T1.14.1 also includes a scoped framework compatibility hook in:

miui.content.pm.ExtraPackageManager.isTrustedAccountSignature()

The additional trust path is limited to:

accountType = com.xiaomi
callingUid  = 1000
serviceUid  = com.xiaomi.account
All unrelated account types and callers continue through the original signature verification logic.

This allows HyperOS Settings to read Xiaomi Account user data through AccountManager without globally disabling Android signature checks.

ThemeManager Compatibility
T1.14.1 also fixes ThemeManager theme switching on the A03.

The original ThemeManager apply path called miui.content.res.ThemeNativeUtils.updateFilePermissionWithThemeContext(), but the required hidden API was blocked by the framework hidden-API blacklist, causing NoSuchMethodError and aborting the apply operation.

The compatibility patch updates the required ThemeNativeUtils methods in /system_ext/framework/miui-framework.jar from blacklist to whitelist.

This restores the normal apply/switch flow, including:

Theme A → Theme B
Theme B → Classic / Default
Classic / Default → Theme A
Repeated theme switching after reboot
The fix does not disable Xiaomi theme DRM validation or globally bypass hidden API enforcement.

Package Integration
The patched Xiaomi Account package is installed as a privileged product application:

/product/priv-app/MIUIXiaomiAccount/MIUIXiaomiAccount.apk
The framework compatibility change is installed at:

/system_ext/framework/miui-framework.jar
The legacy /product/app/MIUIXiaomiAccount/ location is removed.

Verified Account Flow
The verified Xiaomi Account path is:

Settings
    ↓
Xiaomi Account
    ↓
Real Xiaomi Passport authentication
    ↓
AccountManager account creation
    ↓
Xiaomi Account dashboard
    ↓
Settings account integration
Verified functions include:

Real Xiaomi authentication
AccountManager account creation
Xiaomi Account dashboard
Account header display in Settings
Account profile / personal information
Stable Account Settings activity
Reboot persistence
Find Device unavailable fallback
Scope
The primary purpose of T1.14.1 is to make Xiaomi Account usable as a system-integrated identity on the GSI so HyperOS components that depend on a signed-in Xiaomi Account can operate normally.

This does not attempt to recreate every proprietary Xiaomi Cloud, Find Device, or vendor service that is absent from the A03.

Build Integrity
The T1.14.1 image was rebuilt from the T1.14 baseline and verified with:

ext4 e2fsck -fy
file-level diff against T1.14
byte-for-byte telephony preservation checks
Xiaomi Account APK hash verification
miui-framework.jar hash verification
Expected integration files are limited to the Xiaomi Account package, the AccountManager framework hook, and the corresponding obsolete package / runtime artifacts.

Status
T1.14.1 — Xiaomi Account Full Integration

Telephony Milestone Summary
Milestone	Main change	Main result
T1.12	Disabled global MTK component-factory injection	Generic AOSP RIL reached IRadio@1.5
T1.13	Restored MTK factory, changed only RIL creation	MTK UICC compatibility + Generic AOSP RIL
T1.14	Fixed SIM_POWER_STATE_SIM_ON compatibility value	Normal SIM PhoneAccount / call path restored
Forensics Methodology
The project relies heavily on reproducible runtime evidence.

Typical workflow:

1. Reproduce
2. Clear logcat
3. Capture crash / binder / service state
4. Identify first fatal event
5. Locate implementation
6. Disassemble / decompile
7. Patch minimum code path
8. Bind-mount live test
9. Verify runtime behavior
10. Package final image
Useful tools include:

adb
fastboot
debugfs
e2fsck
llvm-objdump
capstone
baksmali
smali
readelf
strings
sqlite3
Python
Android framework / AOSP sources
Live Patching
During development, most userspace experiments are first tested using temporary bind mounts rather than immediately rebuilding and flashing the whole image.

Example:

adb push patched.apk /data/local/tmp/
adb shell mount -o bind \
    /data/local/tmp/patched.apk \
    /system/product/app/Target/Target.apk
After runtime verification, the proven modification can be integrated into the final system image.

This greatly reduces iteration time and keeps the known-good baseline intact.

Image Milestones
Current artifacts follow a sequential milestone model:

T1.5  → HyperOS 1 boot / framework compatibility
T1.6  → Camera compatibility
T1.7  → Xiaomi Account compatibility
T1.8  → ThemeManager stability
T1.10  → Local MTZ theme investigationTheme-packaged system image + Local MTZ theme investigation
T1.11 → Theme UID / stability baseline
T1.12 → Generic AOSP RIL compatibility
T1.13 → Hybrid MTK components + Generic AOSP RIL
T1.14 → SIM power-state / voice call compatibility
Each milestone is intended to be derived from the previous verified baseline rather than rebuilding the ROM from scratch.

Important Design Principle
The project intentionally avoids broad compatibility hacks whenever possible.

Preferred:

missing service
    ↓
return gracefully
instead of:

disable entire subsystem
Preferred:

one failing binary branch
    ↓
minimal patch
instead of:

replace entire framework
Preferred:

preserve vendor HAL
instead of:

replace vendor camera stack
This keeps the amount of platform-specific modification as small as possible.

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

### Investigation status
The Galaxy A03 port combines MediaTek-based HyperOS telephony and IMS components with the original Samsung/Unisoc radio stack.

1. Confirmed Progress

Basic RIL functionality has been achieved.

MediaTek IMS components can communicate with the radio stack to a limited extent.

W111 Settings integration has been completed.

2. Detailed Investigation Findings

The following findings are based on the T1.15 radio logs and observed system behavior.

2.1. MediaTek IMS and Samsung/Unisoc RIL Incompatibility

Several log messages indicate that MediaTek IMS components expect proprietary MediaTek radio interfaces that are not available in the Samsung/Unisoc environment.

Observed issues include:

com.mediatek.ims, particularly IMS_RILA and MwiRIL, repeatedly attempts to access MediaTek-specific interfaces such as IMtkRadioExIms and IMtkRadioExCapProxy.

Repeated java.util.NoSuchElementException errors occur during service lookup.

The telephony framework reports:

Constructor: mPhone.mCi is not instanceof MTKRIL!

The device uses Samsung RIL v5.0 through /vendor/lib64/libsec-ril.so, rather than a MediaTek RIL implementation.

IMS_RILA repeatedly attempts to reconnect to unavailable or disconnected MediaTek radio services, resulting in IMS connection timeouts.

Analysis:

The MediaTek IMS implementation expects a MediaTek-specific RIL interface and associated services. The Samsung/Unisoc radio implementation does not provide the complete set of interfaces expected by the HyperOS IMS components.

This creates a framework-to-vendor compatibility problem rather than simply an application-level failure.

2.2. SIM State and CarrierConfig Problems

The logs also indicate inconsistencies between reported network information and the SIM state maintained by the telephony framework.

Observed issues include:

The radio reports the operator code 45205 (Vietnamobile,my phone region is XXV).

UiccController reports phoneId=0, state=ABSENT.

getImei returns REQUEST_NOT_SUPPORTED.

Subscription-related operations encounter subId=-1.

CarrierConfigLoader reports that CarrierConfig is unavailable or null.

MediaTek IMS reports:

isCarrierConfigSupport: false

defaultSupportVolte: false

Analysis:

The framework appears unable to establish a valid subscription and load the corresponding carrier configuration in the observed log session.

This may prevent MediaTek IMS from enabling or initializing the expected VoLTE functionality.

The reported operator code alone does not prove that SIM identification and subscription registration have completed successfully.

2.3. Samsung Auxiliary Radio Services and RadioConfig Compatibility

Several messages suggest incomplete integration with Samsung-specific radio services.

Observed issues include:

mSehChannelCallback == null [imsd]

Can't read ePDG state

Radio Hal Version is UNKNOWN!

The framework attempts to access IRadioConfig functionality associated with version 1.3.

The available Samsung radio implementation was identified as exposing IRadio 1.5 and IRadioConfig 1.2 in the investigated environment.

Analysis:

The Samsung radio stack relies on additional vendor-specific communication mechanisms that are not necessarily available to the MediaTek-based HyperOS framework.

The missing callback and ePDG state messages indicate incomplete communication with auxiliary Samsung services.

The RadioConfig version difference may also contribute to compatibility issues, although the exact impact requires further investigation of service registration, interface lookup, and fallback behavior.

3. Alternative IMS Implementations Investigated

Several alternative approaches have been considered but are not currently viable.

Approach

Main obstacle

Keep MediaTek IMS

Missing MediaTek-specific services and RIL interface incompatibilities

Replace with AOSP IMS

Missing Unisoc/Samsung-specific radio extensions and vendor dependencies

Port Redmi A5 IMS

Missing framework classes, libraries, services, and an appropriate execution environment

Porting an IMS implementation from another platform requires more than making its APK launch successfully.

It must also understand the telephony framework's requests, translate them into supported radio operations, and return the expected responses and callbacks.

Even successful RIL communication does not guarantee compatibility with the framework or successful VoLTE operation.

4. Current Limitations

Basic radio functionality is available.

Conventional 2G/3G voice calls are working.

MediaTek IMS components have demonstrated limited communication with the radio stack.

IMS integration remains incomplete.

Successful IMS registration over LTE has not been established.

VoLTE is currently unsupported.

5. Investigation Conclusion

The current RIL/IMS problem involves multiple compatibility layers:

HyperOS MediaTek telephony framework.

MediaTek IMS implementation and proprietary radio interfaces.

Samsung RIL v5.0 and Unisoc radio implementation.

Samsung-specific auxiliary services and vendor libraries.

SIM subscription and CarrierConfig integration.

IMS request, response, and callback compatibility.

Replacing the IMS application alone does not resolve these underlying dependencies.

Further development would require deeper investigation of the framework-to-vendor interfaces, missing services, radio protocol compatibility, and the complete IMS registration path.

However, this is only my assessment of the current situation, based on the problems and limitations discovered so far. It is not a final conclusion that VoLTE can never be made to work on this device or this port.

Future research, new technical information, contributions from other developers, or a better understanding of the Samsung/Unisoc radio stack may change this assessment.

Note: These findings describe the investigated T1.15 environment. They should not automatically be treated as verified behavior in every project release.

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
