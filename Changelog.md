# About

This lists the **most notable** changes in AXP.OS <br/>

- 🪩 = OS change
- 🎁 = app update/change
- 💡 = general info
- ✨ = new device

# DivestOS EOL (2024-12-23)

State: 2024-12-30

Since the hard "over and out" cut ([source](https://divestos.org/pages/news#end)) of Divest OS it was unclear if and how AXP.OS will continue.

Main challenges which needs to be solved:

- automating CVE kernel patcher
- automating the ASB patching process
- Hypatia (more a personal thing)
    - creating a forked hypatia app
    - automating signature db updates
- no help from Divest OS is to be expected (no answers received since the official statement)

The kernel patching is essential for an ongoing enhanced security. This part has been checked quickly and it seems to be solvable. Automation is the key though 
and it already has been [started to work](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/cve) on that topic. From what is known currently it *should* be possible to achieve continuing this part and even automate all or whole parts at least. As the process has just been started with it is unclear what challenges are behind the next corner though.

The ASB patching process was and is already part in other projects (e.g. still patching eOS pie) offered by the author and it should be easy to extend this to the AXP.OS project ([ref](https://github.com/sfX-android/automation_scripts/blob/71f195d9c98d8e9a01e361b0032f0f375002e661/roles/eos/g4/tasks/patch_a9.yml#L38)).

Hypatia has been [forked](https://github.com/AXP-OS/packages_apps_hypatia) already, a server has been setup, ci/cd building of the apk works and half of the dozens of signature sources have been [automated](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/hypatiadb) to fetch and convert for hypatia. Atm it is unclear how the project will be named and when it will been released officially though. In any case it is planned to make it available via F-Droid.


## Missing testers

|Device|Comment|
|-|-|
|`hotdogb`|✨ Testers needed: Oneplus 7T (hotdogb) - community [request](https://github.com/AXP-OS/issue-tracker/issues/10)|
|`oriole`|✨ Testers needed: Google Pixel 6 (oriole) - community [request](https://github.com/AXP-OS/issue-tracker/issues/12)|
|`xz2c`|✨ Testers needed: Sony XZ2 compact (xz2c) - community [request](https://github.com/AXP-OS/issue-tracker/issues/13)|

## [WIP] 2025 - January

> [!IMPORTANT]
> If you haven't read the Divest EOL statement, please do so: [here](https://github.com/AXP-OS/build/wiki/Changelog#divestos-eol-2024-12-23)

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2025-01-05](https://source.android.com/docs/security/bulletin/2025-01-01?hl=en)|
|`AXP.OS`|✨ added: Oneplus 6 - [enchilada](https://github.com/AXP-OS/build/wiki/enchilada)|

## 2024 - December

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-12-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-12)|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024.12.03](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024.12.03)|
|`AXP.OS`|🎁 _Play Store_ updated to [v43.7.20-23_84372000](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/43.7.20-23_84372000)|
|`AXP.OS`|🎁 _microG_ updated to [v0.3.4.240913](https://github.com/microg/GmsCore/releases/tag/v0.3.4.240913)|
|`AXP.OS`|🎁🪩 _Magisk_ updated to [v28.1](https://github.com/topjohnwu/Magisk/releases/tag/v28.1)|

:warning: **The following was added with builds starting from 2024-12-18** :warning: _(new builds for existing releases have been started on 2024-12-18)_

|Section|Comment|
|-|-|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024.12.17](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024.12.17)|
|`AXP.OS`|🪩 removed `OEM Unlock` toggle from [developer options](https://github.com/AXP-OS/build/wiki/Bootloader-Lock#oem-unlock-option) to avoid bricks by those wo do not read or understand the impacts (or both)|
|`AXP.OS`|🎁 _microG_ updated to [v0.3.5.240913](https://github.com/microg/GmsCore/releases/tag/v0.3.5.240913)|
|`AXP.OS`|🪩 [signature spoofing](https://github.com/sfX-android/android_vendor_extendrom/issues/48) fix|
|`AXP.OS`|✨ added LG G4 - [H815](https://github.com/AXP-OS/build/wiki/g4)|

> [!IMPORTANT]
> - 💡 _MicroG_ has received a big change. You will be prompted to choose a location provider once while [positon](https://github.com/microg/GmsCore/issues/2636) is suggested by them. It can be changed at any time later of course.
> - 💡 A change made by Google required to adapt the [Advanced Signature Spoofing](https://github.com/AXP-OS/build/wiki/Setup#global-signature-spoofing-toggle) patches coming with AXP.OS. All supported devices will receive that fix asap while it will take a while making the adaption itself. Due to the fact that AXP.OS does not use the LineageOS patches for signature spoofing we cannot just use the available ones.

### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date|
|-|-|
|Google Pixel 4a (sunfish)|[2024-12-10_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-12-10_sunfish_a13) / [2024-12-WIP_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-12-WIP_sunfish_a13)|
|Google Pixel 6a (bluejay)|[2024-12-09_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-12-09_bluejay_a13) / [2024-12-18_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-12-18_bluejay_a13)|
|Google Pixel 7a (lynx)|[2024-12-09_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-12-09_lynx_a13) / [2024-12-19_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-12-19_lynx_a13)|
|Google Pixel 7 pro (cheetah)|[2024-12-09_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-12-09_cheetah_a13) / [2024-12-18_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-12-18_cheetah_a13)|
|LG G4 (h815)|[2024-12-22_h815_a11 (released 2024-12-20)](https://github.com/AXP-OS/manifest/blob/2024-12-22_g4_a11)|
|OnePlus 6T (fajita)|[2024-12-10_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-12-10_fajita_a13) / [2024-12-18_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-12-18_fajita_a13)|
|OnePlus 7T pro (hotdog)|[2024-12-09_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-12-09_hotdog_a13) / [2024-12-18_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-12-18_hotdog_a13)|
|Samsung J5 Pro (j5y17lte)|[2024-12-19_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-12-19_j5y17lte_a10)|
|Samsung S5 (klte)|[2024-12-22_klte_a11](https://github.com/AXP-OS/manifest/blob/2024-12-22_klte_a11) (Magisk v27.0) / [2024-12-23_klte_a11](https://github.com/AXP-OS/manifest/blob/2024-12-23_klte_a11) (Magisk v28.1)|

## 2024 - November

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-11-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-11)|
|`AXP.OS`|💡 new main homepage added: https://axpos.org|
|`AXP.OS`|💡 fixed wrong `remote` tags in [reproducible builds](https://github.com/AXP-OS/build/wiki/Reproducible-builds) manifests|
|`AXP.OS`|💡 added *pseudo* repo [vendor/divested](https://code.binbash.rocks:8443/AXP.OS/vendor_divested) (requires to login) to track what the divest scripts do|
|`AXP.OS`|💡 added repo [vendor/divested-carriersettings](https://code.binbash.rocks:8443/AXP.OS/vendor_divested-carriersettings) (requires to login) which was handled by Ansible before|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024.11.12](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024.11.12)|
|`AXP.OS`|🎁 _Play Store_ updated to [v43.5.26-23_84352600](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/43.5.26-23_84352600)|
|`AXP.OS`|🎁 _F-Droid_ updated to [v1.21.1](https://gitlab.com/fdroid/fdroidclient/-/blob/HEAD/CHANGELOG.md)|
|`AXP.OS`|✨ device added: Samsung S5 ([klte](https://github.com/AXP-OS/build/wiki/klte))|


> [!IMPORTANT]
> - 💡 Note: _MicroG_ has NOT been upgraded to [v0.3.4.240913](https://github.com/microg/GmsCore/releases/tag/v0.3.4.240913) as its release happened just now and we need further testings if the [location bug](https://github.com/microg/GmsCore/issues/2564) is really fixed
> - 💡 Note: _Magisk_ has NOT been upgraded to [v28.0](https://github.com/topjohnwu/Magisk/releases/tag/v28.0) due to the [stub.apk bug](https://github.com/topjohnwu/Magisk/issues/8474) which requires a new Magisk build

### Patches / Reproducible builds

> [!IMPORTANT]
> 💡 This aims to be the first builds which will be **100%** reproducible. All previous releases had some minor issues which got sorted finally.
>
> 💡 So starting with the November releases **you will be able to do 100% identical builds on your own** :tada: 

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date|
|-|-|
|Google Pixel 4a (sunfish)|[2024-11-18_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-11-18_sunfish_a13)|
|Google Pixel 6a (bluejay)|[2024-11-13_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-11-13_bluejay_a13)|
|Google Pixel 7a (lynx)|[2024-11-13_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-11-13_lynx_a13)|
|Google Pixel 7 pro (cheetah)|[2024-11-13_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-11-13_cheetah_a13)|
|OnePlus 6T (fajita)|[2024-11-14_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-11-14_fajita_a13)|
|OnePlus 7T pro (hotdog)|[2024-11-18_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-11-18_hotdog_a13)|
|Samsung J5 Pro (j5y17lte)|[2024-11-19_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-11-19_j5y17lte_a10)|
|Samsung S5 (klte)|[2024-11-20_klte_a11](https://github.com/AXP-OS/manifest/blob/2024-11-20_klte_a11)|

## 2024 - October

💡🥁 **IMPORTANT** 🥁 💡

- Google Pixel 4a (sunfish)

will contain a big change regarding the [reserved partition size](https://github.com/AXP-OS/android_device_google_gs101/commit/fe1741650f5635e05726d678ffeca2ad790995fb). 
usually this shouldn't be a problem and you won't see any difference as the dynamic partition handling should just take care of everything. 
Nevertheless and especially because I cannot **test** builds on this device ensure you have a full backup of all important data **before** applying the October update!

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-10-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-10)|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-10-20](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-10-20) (cheetah,lynx), [v2024-10-21](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-10-21) (all others)|
|`AXP.OS`|🎁 _Play Store_ updated to [v43.1.19-23_84311900](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/43.1.19-23_84311900)|
|`AXP.OS`|🎁 _AuroraStore_ updated to [v4.6.2](https://gitlab.com/AuroraOSS/AuroraStore/blob/HEAD/CHANGELOG)|
|`AXP.OS`|🎁 _F-Droid_ updated to [v1.21.0](https://gitlab.com/fdroid/fdroidclient/-/blob/HEAD/CHANGELOG.md)|
|`AXP.OS`|✨ Testers needed: Sony XZ2 compact (xz2c) - community [request](https://github.com/AXP-OS/issue-tracker/issues/13)|
|`AXP.OS`|✨ Testers needed: OnePlus 7T (hotdogb) - community [request](https://github.com/AXP-OS/issue-tracker/issues/10)|
|`AXP.OS`|✨ WIP: LG G4 (h815) ([state](https://github.com/AXP-OS/issue-tracker/issues/5))|

> [!IMPORTANT]
> - 💡 Note: _MicroG_ has NOT been upgraded to [v0.3.3.240913](https://github.com/microg/GmsCore/releases/tag/v0.3.3.240913) due to the [location bug](https://github.com/microg/GmsCore/issues/2564)
> - 💡 Note: _Magisk_ has NOT been upgraded to [v28.0](https://github.com/topjohnwu/Magisk/releases/tag/v28.0) due to the [stub.apk bug](https://github.com/topjohnwu/Magisk/issues/8474) which requires a new Magisk build
> - ✨ Note: removed **Google Pixel 6 (oriole)** - community [request](https://github.com/AXP-OS/issue-tracker/issues/12) as there are no testers. feel free to re-open at any time.

### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date|State|
|-|-|-|
|Google Pixel 4a (sunfish)|[2024-10-23_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-10-23_sunfish_a13)|99%* covered|
|Google Pixel 6a (bluejay)|[2024-10-21_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-10-21_bluejay_a13)|99%* covered|
|Google Pixel 7a (lynx)|[2024-10-21_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-10-21_lynx_a13)|99%* covered|
|Google Pixel 7 pro (cheetah)|[2024-10-21_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-10-21_cheetah_a13)|99%* covered|
|OnePlus 6T (fajita)|[2024-10-21_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-10-21_fajita_a13)|99%* covered|
|OnePlus 7T pro (hotdog)|[2024-10-21_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-10-21_hotdog_a13)|99%* covered|
|OnePlus 7T pro (hotdogb)|[2024-10-21_hotdogb_a13](https://github.com/AXP-OS/manifest/blob/2024-10-21_hotdogb_a13)|99%* covered|
|Samsung J5 Pro (j5y17lte)|[2024-10-22_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-10-22_j5y17lte_a10)|99%* covered|
|Sony XZ2 compact (xz2c)|[2024-10-23_xz2c_a13](https://github.com/AXP-OS/manifest/blob/2024-10-23_xz2c_a13)|99%* covered|

_(*) please read the known issues in the [Final note](https://github.com/AXP-OS/build/wiki/Reproducible-builds#final-note) topic. 100% reproducible support coming soon._



## 2024 - September

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-09-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-09)|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-09-16](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-09-16)|
|`AXP.OS`|🎁 _Play Store_ updated to [v42.6.23-23_84262300](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/42.6.23-23_84262300)|
|`AXP.OS`|🎁 _AuroraStore_ updated to [v4.6.0](https://gitlab.com/AuroraOSS/AuroraStore/blob/HEAD/CHANGELOG)|
|`AXP.OS`|✨ Testers needed: Google Pixel 6 (oriole) - community [request](https://github.com/AXP-OS/issue-tracker/issues/12)|
|`AXP.OS`|✨ Testers needed: Sony XZ2 compact (xz2c) - community [request](https://github.com/AXP-OS/issue-tracker/issues/13)|
|`AXP.OS`|✨ Testers needed: OnePlus 7T (hotdogb) - community [request](https://github.com/AXP-OS/issue-tracker/issues/10)|
|`AXP.OS`|✨ WIP: LG G4 (h815) ([state](https://github.com/AXP-OS/issue-tracker/issues/5))|


### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date|State|
|-|-|-|
|Google Pixel 4a (sunfish)|[2024-09-19_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-09-19_sunfish_a13)|99%* covered|
|Google Pixel 6a (bluejay)|[2024-09-30_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-09-30_bluejay_a13)|99%* covered|
|Google Pixel 7a (lynx)|[2024-09-19_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-09-19_lynx_a13)|99%* covered|
|Google Pixel 7 pro (cheetah)|[2024-09-18_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-09-18_cheetah_a13)|99%* covered|
|OnePlus 6T (fajita)|[2024-09-19_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-09-19_fajita_a13)|99%* covered|
|OnePlus 7T pro (hotdog)|[2024-09-19_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-09-19_hotdog_a13)|99%* covered|
|OnePlus 7T pro (hotdogb)|[2024-09-19_hotdogb_a13](https://github.com/AXP-OS/manifest/blob/2024-09-19_hotdogb_a13)|99%* covered|
|Samsung J5 Pro (j5y17lte)|[2024-09-30_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-09-30_j5y17lte_a10)|99%* covered|
|Sony XZ2 compact (xz2c)|[2024-09-19_xz2c_a13](https://github.com/AXP-OS/manifest/blob/2024-09-19_xz2c_a13)|99%* covered|

_(*) please read the known issues in the [Final note](https://github.com/AXP-OS/build/wiki/Reproducible-builds#final-note) topic. Full reproducible support coming soon._

## 2024 - August

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-08-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-08)|
|`AXP.OS`|🪩 [Boot debug](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_BOOT_DEBUG) fixed for devices using `/mnt/vendor/persist`|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-08-18](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-08-18)|
|`AXP.OS`|✨ Testers needed: Google Pixel 6 - oriole (community [request](https://github.com/AXP-OS/issue-tracker/issues/12))|
|`AXP.OS`|✨ WIP: Sony xz2 compact - apollo (community [request](https://github.com/AXP-OS/issue-tracker/issues/13))|
|`AXP.OS`|✨ WIP: LG G4 - h815 ([state](https://github.com/AXP-OS/issue-tracker/issues/5))|

Note:  _Play Store was not updated (yet) due to bootloop issues_

### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date|State|
|-|-|-|
|Google Pixel 4a (sunfish)|[2024-08-23_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-08-23_sunfish_a13)|99%* covered|
|Google Pixel 6a (bluejay)|[2024-08-23_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-08-23_bluejay_a13)|99%* covered|
|Google Pixel 7a (lynx)|[2024-08-23_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-08-23_lynx_a13)|99%* covered|
|Google Pixel 7 pro (cheetah)|[2024-08-23_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-08-23_cheetah_a13)|99%* covered|
|OnePlus 6T (fajita)|[2024-08-26_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-08-26_fajita_a13)|99%* covered|
|OnePlus 7T pro (hotdog)|[2024-08-26_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-08-26_hotdog_a13)|99%* covered|
|Samsung J5 Pro (j5y17lte)|[2024-08-24_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-08-24_j5y17lte_a10)|99%* covered|

_(*) please read the known issues in the [Final note](https://github.com/AXP-OS/build/wiki/Reproducible-builds#final-note) topic. Full reproducible support coming soon._

## 2024 - July

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-07-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-07)|
|`DivestOS`|🪩 The new CarrierSettings option can be enabled for supported versions (>= A11) in `Android Settings -> Security`|
|`AXP.OS`|💡 removed OnePlus 7T (hotdogb) request as there was [no feedback](https://github.com/AXP-OS/issue-tracker/issues/10) since months|
|`AXP.OS`|🪩 added missing AVB support for Samsung J5|
|`AXP.OS`|🪩 added missing upgrade Magisk hint for older devices (Android 10 and lower)|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-07-15](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-07-15)|
|`AXP.OS`|🎁 _Play Store_ updated to [v41.8.14-23_84181400](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/41.8.14-23_84181400)|
|`AXP.OS`|✨ WIP: Google Pixel 6 - oriole (community [request](https://github.com/AXP-OS/issue-tracker/issues/12))|
|`AXP.OS`|✨ WIP: Sony xz2 compact - apollo (community [request](https://github.com/AXP-OS/issue-tracker/issues/13))|
|`AXP.OS`|✨ WIP: LG G4 - h815 ([state](https://github.com/AXP-OS/issue-tracker/issues/5))|


### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date|State|
|-|-|-|
|Google Pixel 4a (sunfish)|[2024-07-24_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-07-24_sunfish_a13)|90%* covered, covers build 2024-07-**22**|
|Google Pixel 6 (oriole)|[2024-07-25_oriole_a13](https://github.com/AXP-OS/manifest/blob/2024-07-25_oriole_a13)|90%* covered|
|Google Pixel 6a (bluejay)|[2024-07-18_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2024-07-18_bluejay_a13)|90%* covered|
|Google Pixel 7a (lynx)|[2024-07-18_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-07-18_lynx_a13)|90%* covered|
|Google Pixel 7 pro (cheetah)|[2024-07-18_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2024-07-18_cheetah_a13)|90%* covered|
|OnePlus 6T (fajita)|[2024-07-19_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-07-19_fajita_a13)|90%* covered|
|OnePlus 7T pro (hotdog)|[2024-07-19_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-07-19_hotdog_a13)|90%* covered|
|Samsung J5 Pro (j5y17lte)|[2024-07-22_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-07-22_j5y17lte_a10)|90%* covered|

_(*) please read the known issues in the [Final note](https://github.com/AXP-OS/build/wiki/Reproducible-builds#final-note) topic. Full reproducible support coming soon._


## 2024 - June

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-06-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-06)|
|`DivestOS` `AXP.OS`|🪩 Option to select a different update server (`stable` or `UNSTABLE`) within the Updater|
|`AXP.OS`|🪩 Default wallpaper [changed](https://github.com/AXP-OS/build/commit/8c8a1d05146e4166bb40538490d567a6ad174455)|
|`AXP.OS`|🪩 added a hint during the OTA process to unhide the Magisk app|
|`AXP.OS`|🎁 _Neo Launcher_ default permissions added (>=A12 [here](https://github.com/sfX-android/android_vendor_extendrom/blob/main/extra/er_default-permissions-neolauncher.xml), <A12 [here](https://github.com/sfX-android/android_vendor_extendrom/blob/main/extra/er_default-permissions-neolauncher_legacy.xml))|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-05-23](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-05-23)|
|`AXP.OS`|🎁 _F-Droid_ updated to [v1.20.0](https://gitlab.com/fdroid/fdroidclient/-/blob/HEAD/CHANGELOG.md)|
|`AXP.OS`|🎁 _AuroraStore_ updated to [v4.5.1***](https://gitlab.com/AuroraOSS/AuroraStore/blob/HEAD/CHANGELOG)|
|`AXP.OS`|🎁 _AuroraServices_ _**REMOVED**_ as it is now [deprecated](https://gitlab.com/AuroraOSS/AuroraStore/-/issues/967) and will stop working with v4.5.0|
|`AXP.OS`|🎁 _microG_ updated to [v0.3.2.240913](https://github.com/microg/GmsCore/releases/tag/v0.3.2.240913)|
|`AXP.OS`|🎁 _Play Store_ updated to [v41.0.28-23_84102800](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/41.0.28-23_84102800)|
|`AXP.OS`|💡 AXP.OS _changelog_ added (this page) and set in Updater and release info|
|`AXP.OS`|💡 All _kernels_ have been forked for [reproducible builds](https://github.com/AXP-OS/build/wiki/Reproducible-builds) and showing patching results via git|
|`AXP.OS`|💡 Any _origin repository_ (LOS/AOSP) which has been patched got forked for [reproducible builds](https://github.com/AXP-OS/build/wiki/Reproducible-builds) and showing patching results via git|
|`AXP.OS`|✨ device added: Google Pixel 7a ([lynx](https://github.com/AXP-OS/build/wiki/lynx))|

> [!IMPORTANT]
> 💡 check the new documentation regarding reproducible builds [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) 💡

_(***) if you cannot see the "anonymous login" option clear the app storage (not just the cache)_

### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details

|Device|Manifest & Release date|State|
|-|-|-|
|Google Pixel 4a (sunfish)|[2024-06-24_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2024-06-24_sunfish_a13)|90%* covered|
|Google Pixel 6a (bluejay)|N/A|planned for next update|
|Google Pixel 7a (lynx)|[2024-06-20_lynx_a13](https://github.com/AXP-OS/manifest/blob/2024-06-20_lynx_a13)|90%* covered|
|Google Pixel 7 pro (cheetah)|[2024-06-17_cheetah](https://github.com/AXP-OS/manifest/blob/2024-06-17_cheetah/axp_cicd.xml.repr)|major parts covered only|
|OnePlus 6T (fajita)|[2024-06-21_fajita_a13](https://github.com/AXP-OS/manifest/blob/2024-06-21_fajita_a13)|90%* covered|
|_OnePlus 7T (hotdogb - on hold)_|N/A|still [waiting](https://github.com/AXP-OS/issue-tracker/issues/10) for community feedback|
|OnePlus 7T pro (hotdog)|[2024-06-24_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2024-06-24_hotdog_a13)|90%* covered|
|Samsung J5 Pro (j5y17lte)|[2024-06-20_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-06-20_j5y17lte_a10)|90%* covered|

_(*) please read the known issues in the [Final note](https://github.com/AXP-OS/build/wiki/Reproducible-builds#final-note) topic. Full reproducible support with next update first._

## 2024 - May

postponed due to heavy internal restructuring

## 2024 - April

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-04-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-04)|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-04-18](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-04-18) and added to supported devices|
|`AXP.OS`|🎁 _AuroraStore_ updated to [v4.4.3](https://gitlab.com/AuroraOSS/AuroraStore/blob/HEAD/CHANGELOG)|
|`AXP.OS`|✨ devices added: Google Pixel 6a ([bluejay](https://github.com/AXP-OS/build/wiki/bluejay)), Google Pixel 7 pro ([cheetah](https://github.com/AXP-OS/build/wiki/cheetah))|

## 2024 - March

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-03-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-03)|

## 2024 - February

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-02-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-02)|
|`AXP.OS`|🎁🪩 _Magisk_ updated to [v27.0](https://github.com/topjohnwu/Magisk/releases/tag/v27.0)|

## 2024 - January

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-01-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-01)|
|`AXP.OS`|✨ device added: Google Pixel 4a ([sunfish](https://github.com/AXP-OS/build/wiki/sunfish))|

## 2023

Older changes can be reviewed [here](https://github.com/AXP-OS/build/commits/axp/) and [here](https://divestos.org/pages/news).
