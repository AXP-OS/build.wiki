# About

several standardized copy snippets for documentation and issue handling

### accepting a device request

```
## current implementation state of this device request

:tada: **Congratulations!**
Your device request has been accepted after an initial (rough) check. This means that the standard process for introducing this device into AXP.OS will now begin. The following overview shows the current status. Please avoid asking for any ETA's (Estimated Time of Arrival).

_Please note: Even if this does not happen often, it may turn out during this process that a device CANNOT be included after all. This may be for technical reasons, but may also be due to a lack of co-operation on the part of the requester._

**This is a status page for information purposes only and will be updated by the AXP.OS team on an ongoing basis.**

**There is no action required from your site unless you get contacted.**

- [ ] update [AXP.OS manifest](https://github.com/AXP-OS/manifest)
- [ ] setup [vendor/firmware](https://code.binbash.rocks:8443/AXP.OS/vendor_firmware)
- [ ] setup [automation repo](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp)
- [ ] setup semaphore
- [ ] prepare DL+OTA server
- [ ] build
    - **_OPTIONAL_** (_only required when a device is NOT(!) supported by DOS_):
    - [ ] enable [verity](https://github.com/AXP-OS/build/blob/a4536167f37731618f83045b9996cf9b4552520b/Scripts/Common/Enable_Verity.sh#L293)
    - [ ] if kernel defconfig can't be found: add it manually to [getDefconfig](https://github.com/AXP-OS/build/blob/a1508ef817cded844cb984131e0868b2cbc84801/Scripts/Common/Functions.sh#L873)
    - [ ] if it does not _compile_: follow [generate & test kernel patches](port-guide#generate--test-kernel-patches) and add exceptions to [Fix_CVE_Patchers.sh](https://github.com/AXP-OS/build/blob/axp/Scripts/Common/Fix_CVE_Patchers.sh)
    - [ ] if it does not _boot_: overwrite the device default CONFIG (e.g. like [this](https://github.com/sfX-android/automation_scripts/blob/d20f7dce494c72e956eb4e7efde2c0705cb969b3/roles/axp/common/templates/divested.vars.j5y17lte.j2#L13C8-L13C28))
- [ ] provide a public beta version
- [ ] test of all AXP.OS [core features](Features)
- [ ] if applicable: test bootloader re-lock
- [ ] add/update device guide in [the AXP.OS wiki](https://github.com/AXP-OS/build/wiki)
- [ ] update website
- [ ] announce on XDA
```

### new wiki page

copy snippet for :warning: BETA:warning:  wiki entries

~~~
# :warning: THIS DEVICE IS IN BETA :warning: 

This device (and the whole page you are currently reading) is currently in beta phase and so **things might not work properly or completely fail.** In particular this includes the need to reset the device and/or you might **loose any data** during the process.

Ensure you have **a full backup** of all your data and proceed only if you are aware of the risk of data loss and unexpected behavior.

If you would like to help getting this **stable** soon then report any issues found in the [support channel](https://github.com/AXP-OS/build/wiki#support).
~~~

snippet for a whole new page

```
# Installation guide: <FULLDEVICENAME>

## Overview

### Flavors

The following [flavors](AOS‐Flavors) are available for this device. If there is a flavor missing you can request it via a [FR request](https://code.binbash.rocks/AXP.OS-public/issue-tracker/issues/new/choose).

- [ ] Regular
- [ ] Slim

If you want to switch between flavors you have to follow [flavors](AOS‐Flavors).

### Support level

verified & tested: **by the [AXP team](support-levels#by-the-axp-team)**
verified & tested: **by the [AXP community](support-levels#by-the-axp-community)**

### Known issues

- General [Known Issues](Known-Issues)
    - Specific for [<CODENAME>](Known-Issues#<ANCHOR>)
- Issue tracker [won't fix](https://code.binbash.rocks/AXP.OS-public/issue-tracker/issues?type=all&state=closed&labels=36)

## Firmware

AXP.OS for the <FULLDEVICENAME> includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

## Install / Upgrade

See: [Install (A/B)](Installation-on-A‐B-devices)
See: [Install](Installation-on-Non-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **yes | no** 

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device and flavor(!) but won't change during updates (at least not without a notice).

Here are both ones for *<DEVICECODENAME>*.

_**If you see a different ID during boot you should immediately request [support](home#support) and stop using the device!**_

#### Regular build

#### Slim build

## XDA thread

see [here](https://xdaforums.com/TBD)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/TBD` (see [Logs](Grab-Logs))
```

### New device: community testers

```
A test build has been released :tada: !
Check it out here:
- [download](https://leech.binbash.rocks:8008/axp-slim/enchilada/tests/)

## YOUR feedback is required:

1. copy the following snippet
2. add a new comment with that snippet as content
3. save it
4. go through the list and tick each item you have tested
```

### New device: features - Regular

```
## Tested AXP.OS (Regular) core features

- [ ] current ASB patch - System (`Android Settings -> Info/About Phone -> Android Version` must be current)
- [ ] current ASB patch - Kernel (`Android Settings -> Info/About Phone -> Kernel version -> build date` must be current. Kernel version must have `-pXXX` inside the version string)
- [ ] paste a screenshot of the Android version screen (must show `AXP.OS version, Android security update, Kernel version`)
- [ ] SELinux enforced (`Android Settings -> Privacy -> Trust`)
- [ ] Encryption enforced (`Android Settings -> Privacy -> Trust`)
- [ ] pre-rooted (`Magisk App -> "Magisk" must be shown as "installed"`)
- [ ] signature spoofing support (see Enable [Google Support](https://github.com/AXP-OS/build/wiki/Setup#optional-activate-google-support))
- [ ] microG included (`microG Settings -> Selftest -> ensure all checkboxes are ticked`)
- [ ] current [Google Play Store](https://github.com/AXP-OS/microg-phonesky-iap-support/releases) included
- [ ] Enable WireGuard VPN Kernel module (`Wireguard App -> grant root -> enable kernel support in settings`)
- [ ] OpenEUICC app included for devices supporting euicc ([Enable eSIM](https://github.com/AXP-OS/build/wiki/Frequently-Asked-Questions#esim-management))
- [ ] Home Launcher Neo Launcher included
- [ ] F-Droid included
    - [ ] extended list of F-Droid repositories (`F-Droid App -> Repositories -> find Molly, Molly FOSS, nailyk, Threema, FUTO, Cromite, IzzyOnDroid`)
- [ ] AuroraStore App included
- [ ] AOSmium WebView installed (`Developer Options -> WebView implementation`)
- [ ] boot debug log added (`adb shell ls -la [DEVICE-BOOT-DEBUG-PATH]/boot_debug` [DEVICE-BOOT-DEBUG-PATH] is defined in the [install guide](https://github.com/AXP-OS/build/wiki/installation-guides). Add the output in a comment)
- [ ] OTA update
- [ ] `OEM unlock` option is **NOT** shown in developer options
- [ ] locking the bootloader on supported devices (see the device [wiki page](https://github.com/AXP-OS/build/wiki/installation-guides))
```

### New device: features - Slim

```
## Tested AXP.OS (Slim) core features

- [ ] current ASB patch - System (`Android Settings -> Info/About -> Android Version` must be current)
- [ ] current ASB patch - Kernel (`Android Settings -> Info/About -> Kernel version -> build date` must be current. Kernel version must have `-pXXX` inside the version string)
- [ ] paste a screenshot of the Android version screen (must show `AXP.OS version, Android security update, Kernel version`)
- [ ] SELinux enforced (`Android Settings -> Privacy -> Trust`)
- [ ] Encryption enforced (`Android Settings -> Privacy -> Trust`)
- [ ] microG install test (microG is NOT included within Slim builds but its usage has been prepared):
    - [ ] Install [microG](https://github.com/microg/GmsCore/wiki/Installation)
    - [ ] signature spoofing support (see Enable [Google Support](https://github.com/AXP-OS/build/wiki/Setup#optional-activate-google-support))
    - [ ]`microG Settings -> Selftest -> ensure all checkboxes are ticked`
- [ ] OpenEUICC app included for devices supporting euicc ([Enable eSIM](https://github.com/AXP-OS/build/wiki/Frequently-Asked-Questions#esim-management))
- [ ] F-Droid included
    - [ ] extended list of F-Droid repositories (`F-Droid App -> Repositories -> find Molly, Molly FOSS, nailyk, Threema, FUTO, Cromite, IzzyOnDroid`)
- [ ] AuroraStore App included
- [ ] AOSmium WebView installed (`Developer Options -> WebView implementation`)
- [ ] OTA update
- [ ] `OEM unlock` option is **NOT** shown in developer options
- [ ] locking the bootloader on supported devices (see the device [wiki page](https://github.com/AXP-OS/build/wiki/installation-guides))
```

### XDA post

~~~
[ROM][A>>>ANDROIDVERSION<<<][OFFICIAL][microG][hardened][>>>CODENAME<<<] AXP.OS >>>LOSVERSION<<<
~~~
~~~
[HEADING=1][CENTER][IMG]https://avatars.githubusercontent.com/u/139685517?s=200&v=4[/IMG][/CENTER][/HEADING]
[HEADING=1][CENTER]AXP.OS (short for "Advanced XPerience OS")[/CENTER][/HEADING]
[HEADING=1][CENTER]is a more private and more secure aftermarket mobile operating system.[/CENTER][/HEADING]
[CENTER]
So what the.. is [B][I]that[/I][/B] now?

[I]AXP.OS is nothing for the average user! You really have to know what you are doing as it comes with several features which can EASILY brick your device.
Not just that but if you get infected by malware it can cause serious damage to the whole system, your privacy, expose contacts, and cause serious other trouble. This is not directly related to AXP.OS, but since AXP.OS offers a lot of freedom, you also have a high degree of personal responsibility.

If you know what you do though, not clicking on every dubious attachment of an Email, not downloading APK's from random websites, think before act and keeping AXP.OS updated, then go on.

The main goal of AXP.OS is to provide a security and privacy oriented OS, but trying to keep the balance between these two things and advanced functionality.[/I]


Read all about [B]AXP.OS[/B] on its [URL='https://axpos.org']homepage[/URL]

[/CENTER]
[HEADING=1][CENTER][B]Installation Guide:[/B] [URL='https://github.com/AXP-OS/build/wiki/<<REPLACE-WITH-CODENAME>>']here[/URL][/CENTER][/HEADING]
[HEADING=1][CENTER]-> skip that ^^^ and you WILL fail <-[/CENTER][/HEADING]
[HEADING=1][CENTER][B]Download:[/B] [URL='https://axpos.org/dl.html']there[/URL][/CENTER][/HEADING]
[HEADING=1][CENTER][/CENTER][/HEADING]
[HEADING=1][CENTER]Support:[/CENTER][/HEADING]
[HEADING=2][CENTER]via this thread and [URL='https://github.com/AXP-OS/build/wiki#support']here[/URL][/CENTER][/HEADING]

[HEADING=2][B]Sources[/B][/HEADING]
- LineageOS [URL='https://github.com/LineageOS/android/tree/lineage-<<REPLACE-WITH-DEVICE-VERSION>>']manifest[/URL]
- AXP.OS [URL='https://github.com/AXP-OS/manifest/blob/axp-a<<REPLACE-WITH-DEVICE-VERSION>>/axp.xml']manifest[/URL] (extends the LOS one, including the related related kernel [URL='https://<<REPLACE-WITH-DEVICE-KERNEL>>']source[/URL])
- Note: AXP.OS supports fully [URL='https://github.com/AXP-OS/build/wiki/Reproducible-builds']re-producible builds[/URL]
 
[HEADING=2]Credits[/HEADING]
- LineageOS project
- DivestOS project
~~~