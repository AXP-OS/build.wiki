# About

This guide describes roughly how to bring-up a new device for AXP.OS.

Main checklist tasks (copy template for the issue tracker):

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

copy snippet for :warning: BETA:warning:  wiki entries

~~~
# :warning: THIS DEVICE IS IN BETA :warning: 

This device (and the whole page you are currently reading) is currently in beta phase and so **things might not work properly or completely fail.** In particular this includes the need to reset the device and/or you might **loose any data** during the process.

Ensure you have **a full backup** of all your data and proceed only if you are aware of the risk of data loss and unexpected behavior.

If you would like to help getting this **stable** soon then report any issues found in the [support channel](https://github.com/AXP-OS/build/wiki#support).
~~~

copy snippet for a new wiki page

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

copy snippet for community testers

```
Testing feedback required:

1. copy the following snippet
2. add a new comment with that snippet as content
3. save it
4. go through the list and tick each item you have tested
```

```
## Tested AXP.OS (Regular) core features

- [ ] current ASB patch - System (`Android Settings -> Info/About Phone -> Android Version` must be current)
- [ ] current ASB patch - Kernel (`Android Settings -> Info/About Phone -> Kernel version -> build date` must be current. Kernel version must have `-pXXX` inside the version string)
- [ ] paste a screenshot of the Android version screen (must show `AXP.OS version, Android security update, Kernel version`)
- [ ] SELinux enforced (`Android Settings -> Privacy -> Trust`)
- [ ] Encryption enforced (`Android Settings -> Privacy -> Trust`)
- [ ] pre-rooted (`Magisk App -> "Magisk" must be shown as "installed"`)
- [ ] signature spoofing support (see Enable [Google Support](Setup#optional-activate-google-support))
- [ ] microG included (`microG Settings -> Selftest -> ensure all checkboxes are ticked`)
- [ ] current [Google Play Store](https://github.com/AXP-OS/microg-phonesky-iap-support/releases) included
- [ ] Enable WireGuard VPN Kernel module (`Wireguard App -> grant root -> enable kernel support in settings`)
- [ ] OpenEUICC app included for devices supporting euicc ([Enable eSIM](Frequently-Asked-Questions#esim-management))
- [ ] Home Launcher Neo Launcher included
- [ ] F-Droid included
    - [ ] extended list of F-Droid repositories (`F-Droid App -> Repositories -> find Molly, Molly FOSS, nailyk, Threema, FUTO, Cromite, IzzyOnDroid`)
- [ ] AuroraStore App included
- [ ] AOSmium WebView installed (`Developer Options -> WebView implementation`)
- [ ] boot debug log added (`adb shell ls -la [DEVICE-BOOT-DEBUG-PATH]/boot_debug` [DEVICE-BOOT-DEBUG-PATH] is defined in the [install guide](installation-guides). Add the output in a comment)
- [ ] OTA update
- [ ] `OEM unlock` option is **NOT** shown in developer options
- [ ] locking the bootloader on supported devices (see the device [wiki page](installation-guides))
```

```
## Tested AXP.OS (Slim) core features

- [ ] current ASB patch - System (`Android Settings -> Info/About -> Android Version` must be current)
- [ ] current ASB patch - Kernel (`Android Settings -> Info/About -> Kernel version -> build date` must be current. Kernel version must have `-pXXX` inside the version string)
- [ ] paste a screenshot of the Android version screen (must show `AXP.OS version, Android security update, Kernel version`)
- [ ] SELinux enforced (`Android Settings -> Privacy -> Trust`)
- [ ] Encryption enforced (`Android Settings -> Privacy -> Trust`)
- [ ] microG install test (microG is NOT included within Slim builds but its usage has been prepared):
    - [ ] Install [microG](https://github.com/microg/GmsCore/wiki/Installation)
    - [ ] signature spoofing support (see Enable [Google Support](Setup#optional-activate-google-support))
    - [ ]`microG Settings -> Selftest -> ensure all checkboxes are ticked`
- [ ] OpenEUICC app included for devices supporting euicc ([Enable eSIM](Frequently-Asked-Questions#esim-management))
- [ ] F-Droid included
    - [ ] extended list of F-Droid repositories (`F-Droid App -> Repositories -> find Molly, Molly FOSS, nailyk, Threema, FUTO, Cromite, IzzyOnDroid`)
- [ ] AuroraStore App included
- [ ] AOSmium WebView installed (`Developer Options -> WebView implementation`)
- [ ] OTA update
- [ ] `OEM unlock` option is **NOT** shown in developer options
- [ ] locking the bootloader on supported devices (see the device [wiki page](installation-guides))
```

# Requirements

There must be an official LineageOS build or/and an official DivestOS build. You can still proceed but there is no guarantee that your build becomes official without. If unsure ask first.

# Device

## update AXP.OS manifest

add all device, common, firmware etc in: https://github.com/AXP-OS/manifest

## Prepare your device trees

#### include AXP.OS

add the following into any the device's `<device>.mk`:

```
# enable AXP.OS vendor
$(call inherit-product, vendor/axp/config/common.mk)
```

#### fix your proprietary-files.txt

ensure you have a proper defined `proprietary-files.txt` in all your device trees as these are used by the Divest patcher.

if you never had updated that file (as this is nothing you actually need for other custom OS') and you are sure that your `vendor/<vendor-name>/<device>/<device>-vendor.mk` is set up correctly you can _generate_ this file like [this](https://github.com/LGgFour/android_device_lge_g4-common/blob/8d2ef6430dceac4144dec8f4b34c4c6659a63794/proprietary-files.txt#L1-L6).

#### remove extendrom inclusions

Check that you have no [extendrom](https://github.com/sfX-android/android_vendor_extendrom) inclusions anywhere. E.g. search for it like:

`grep -r "extendrom" device/`

AXP.OS includes extendrom by default so this would conflict with any manual inclusions.

## extract and push vendor/firmware

1. extract the latest vendor OTA (e.g. by [ROME](https://code.binbash.rocks:8443/mAid/android_rome)) for ZIPs or [SALT](https://github.com/steadfasterX/salt) for KDZ's. **Example sources** where you can find those are:
   - _NOTE1: ensure you select a trusted source, I cannot guarantee that the following are trusted though!_
   - _NOTE2: ensure you choose the latest "global" one (i.e. never provider specific ones) for the supported Android version (which is reflected by the device tree branch name)_
   - OnePlus: e.g. on [XDA](https://www.google.com/search?q=site%3Axdaforums.com+OTA+oneplus+%3CREPLACE-WITH-DEVICE-NAME%3E)
   - Google Pixel: [here](https://developers.google.com/android/ota)
   - LG: e.g. [here](https://lgrom.com/) or [here](https://lg-firmwares.com/)
   - Samsung: e.g. [here](https://sfirmware.com/) or [here](https://samfrew.com/)
   - use www.google.com to find more/better ones!
1. ensure you have access to the [vendor_firmware repo](https://code.binbash.rocks:8443/AXP.OS/vendor_firmware). it is **not public** but you will be able to access it once you have registered and logged in!
1. add all required (which highly depends on the device) firmware files (bootloader + firmware / modem) to LFS:
    - `cd vendor/firmware/<model>`
    - `git lfs install` (this is a one-time thing per user)
    - `git lfs track "*.img"`
    - `git add .gitattributes`
    - `git add *.img`
1. copy `Android.mk`, `AndroidBoardVendor.mk` and `0SOURCE` from any of the existing ones (e.g. hotdog)
1. adjust all files according to the device and img files you extracted and add the exact OTA identifier to `0SOURCE`

## create an engineering build

1. set `axp_build_eng = true` , e.g. in your semaphore environment
1. build as usual and fix all issues ;)

keep in mind that official devices must be **enforcing**, so you need to solve all _needed_ denials **correctly** (i.e. not opening too much or the wrong way, see [here for a rough guide](https://gist.github.com/steadfasterX/e674749d6ca475ca8f4facdb7244e964)).

## find permission denials

To find missing permissions when bringing up a new device, enable transitional log mode:

`ro.control_privapp_permissions=log`

source and details: [here](https://source.android.com/docs/core/permissions/perms-allowlist#finding-missing-permissions)

## Set/Upgrade device encryption

See [Device Encryption](https://github.com/AXP-OS/build/wiki/Device-Encryption)

# Kernel patching

Devices which are not supported by DivestOS must follow some extra steps to get the kernel patched as well:

### generate & test kernel patches

1. get latest CVE patcher:<br/>
`wget "http-URL-to-cve_patcher.jar" -O cve_patcher.jar`
1. find your kernel version in `../../Scripts/Common/Fix_CVE_Patchers.sh` and add `kernel_<vendor>_<device>.sh` to the `#Loose versioning hacks` section
1. create a kernel specific CVE patcher script (& applying the result):<br/>
`startPatcher kernel_<vendor>_<device>`
1. `mka bootimage`
1. if it does not compile find the corresponding `apply` line in `../../Scripts/LineageOS-<VERSION>/CVE_Patchers/android_kernel_<vendor>_<device>.sh`. <br/>as this is not straight forward you can make use of this little helper:<br/>
`../../Scripts/cve_find_patch.sh '<SEARCHSTRING>'`<br/>
outcomment the resulting line(s) in `../../Scripts/LineageOS-<VERSION>/CVE_Patchers/android_kernel_<vendor>_<device>.sh` and write it down (you will need it later)
1. reset your kernel dir:<br/>
`repo forall -j6 kernel/<vendor>/<device> -c "git am --abort; git rebase --abort; git reset --hard"`
1. apply the patches again:<br/>
`bash ../../Scripts/LineageOS-<VERSION>/CVE_Patchers/android_kernel_<vendor>_<device>.sh`
1. repeat step 4-7 until it compiles and comment the problematic one out. you need those later!
1. test if it boots<br/>
<br/>if **not**:<br/>
1. edit `../../Scripts/LineageOS-<VERSION>/CVE_Patchers/android_kernel_<vendor>_<device>.sh`
1. do a 50%-revert, i.e. out-comment the last 50% of the not (yet) outcommented `apply` lines in this file
1. reset your kernel dir:<br/>
`repo forall -j6 kernel/<vendor>/<device> -c "git am --abort; git rebase --abort; git reset --hard"`
1. apply the 50%-reverted patches:<br/>
`bash ../../Scripts/LineageOS-<VERSION>/CVE_Patchers/android_kernel_<vendor>_<device>.sh`
1. repeat beginning at **step 4**
1. if it boots though: repeat but in step 8 revert the last 50%-reverted block (i.e. let them apply again. the goal is to identify the patches preventing from boot)

once you have identified **ALL** problematic apply rule(s):

1. add them to the out-commenter (`../../Scripts/Common/Fix_CVE_Patchers.sh`): <br/>
`commentPatches android_kernel_<vendor>_<device>.sh "XXX" "YYY"`<br/>
1. test if the out-commenter works:<br/>
~~~
CROOT=$PWD
cd ../../Scripts/LineageOS-<VERSION>/CVE_Patchers
bash /home/androidsource/do-not-touch/axp/Scripts/Common/Fix_CVE_Patchers.sh
cd $CROOT
~~~
check: `../axp/Scripts/LineageOS-<VERSION>/CVE_Patchers/android_kernel_<vendor>_<device>.sh`


### troubleshooting kernel patching

- if kernel defconfig can't be found: add it manually to [getDefconfig](https://github.com/AXP-OS/build/blob/a1508ef817cded844cb984131e0868b2cbc84801/Scripts/Common/Functions.sh#L873)
- if it does not _compile_: follow [generate & test kernel patches](https://github.com/AXP-OS/build/wiki/port-guide#generate--test-kernel-patches) and add exceptions to [Fix_CVE_Patchers.sh](https://github.com/AXP-OS/build/blob/axp/Scripts/Common/Fix_CVE_Patchers.sh)
- if it does not _boot_: overwrite the device default CONFIG (e.g. like [this](https://github.com/sfX-android/automation_scripts/blob/d20f7dce494c72e956eb4e7efde2c0705cb969b3/roles/axp/common/templates/divested.vars.j5y17lte.j2#L13C8-L13C28))

# Build-Process automation

## axp / device

1. create a new folder named like the codename of your device in [https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp).
1. copy the content from any of the existing ones into that folder so you have all required variables and stuff there.

Adjust the main device variables file: `roles/axp/<device-codename>/vars/main.yml`. For sure you want to change these:

- `target_model_full`
- `target_kernel_dir` (must match the [manifest](https://github.com/AXP-OS/manifest))
- `dtree_cl` (must match the [manifest](https://github.com/AXP-OS/manifest))
- `cdtree_cl` (must match the [manifest](https://github.com/AXP-OS/manifest))
- `kernel_cl` (must match the [manifest](https://github.com/AXP-OS/manifest))

## OPTIONAL: axp / common

the following is needed only when you want to overwrite the [global common variables](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/templates/divested.vars.j2) and can be skipped otherwise.

1. create a new template in [https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/templates](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/templates) 
1. name it `divested.vars.<device-codename>.j2` (e.g. `divested.vars.hotdog.j2`)
1. copy the content from another device, e.g. from [hotdog](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/templates/divested.vars.hotdog.j2). Note: it is fully ok if it contains just the comments block as it acts as an override for the defaults only.

## XDA copy template

~~~
[ROM][A>>>ANDROIDVERSION<<<][OFFICIAL][microG][hardened][>>>CODENAME<<<] AXP.OS >>>LOSVERSION<<<
~~~
~~~
[HEADING=1][CENTER][IMG]https://avatars.githubusercontent.com/u/139685517?s=200&v=4[/IMG][/CENTER][/HEADING]
[HEADING=1][CENTER]AXP.OS (short for "Advanced XPerience OS")[/CENTER][/HEADING]
[HEADING=1][CENTER]is a more private and more secure aftermarket mobile operating system based on [URL='https://divestos.org/']DivestOS[/URL].[/CENTER][/HEADING]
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