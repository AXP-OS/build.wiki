# About

This lists the **most notable** changes in AXP.OS <br/>

- 🪩 = OS change
- 🎁 = app update/change
- 💡 = general info
- ✨ = new device

# DivestOS EOL (2024-12-23)

State: `2025-01-06`

Since the hard "over and out" cut ([source](https://divestos.org/pages/news#end)) of Divest OS it was unclear if and how AXP.OS will continue.

Main challenges which need to be solved:

- [ ] automating CVE kernel patcher
- [x] automating the ASB patching process
- [ ] Hypatia (more a personal thing)
    - [x] creating a forked hypatia app
    - [ ] automating signature db updates
    - [ ] F-Droid release
- [ ] Webview replacement / automating Mulch patching
    - [ ] F-Droid release (undecided if)
- unfortunately I cannot reach the Divest OS dev since the official statement which would make several tasks way easier..

The **kernel patching** is essential for an ongoing enhanced security. This part has been checked quickly and it seems to be solvable. Automation is the key though 
and it already has been [started to work](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/cve) on that topic. From what is known currently it *should* be possible to achieve continuing this part and even automate all or whole parts at least. As the process has just been started with it is unclear what challenges are behind the next corner though.

The **ASB patching** process was and is already part in other projects (e.g. still patching eOS pie) offered by the author and it should be easy to extend this to the AXP.OS project ([ref](https://github.com/sfX-android/automation_scripts/blob/71f195d9c98d8e9a01e361b0032f0f375002e661/roles/eos/g4/tasks/patch_a9.yml#L38)).

**Hypatia** has been [forked](https://github.com/AXP-OS/packages_apps_hypatia) already, a server has been setup, ci/cd building of the apk works and half of the dozens of signature sources have been [automated](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/hypatiadb) to fetch and convert for hypatia. Atm it is unclear how the project will be named and when it will been released officially though. In any case it is planned to make it available via F-Droid.

**Webview** will be continued and work on that also has been [started](https://code.binbash.rocks:8443/AXP.OS/webview_mulch).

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

## 2024 - 2023

Older changes are documented [here](Changelog_2024‐2023).
