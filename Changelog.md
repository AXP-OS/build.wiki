# About

This lists the **most notable** changes in AXP.OS <br/>

- 🪩 = OS change
- 🎁 = app update/change
- 💡 = general info
- ✨ = new device

#### `ASB patch level`

Each month Google releases an Android Security Bulletin ("ASB") which contains important patches and marked with 2 different patch dates ([details](https://source.android.com/docs/security/bulletin/2025-01-01#Common-questions-and-answers)).

The following explains their meaning for AXP.OS:

|Patch date|STOCK OS|AXP.OS|
|-|-|-|
|`YYYY-MM-01`|Android platform fixes|Android platform fixes|
|`YYYY-MM-05`|Upstream Linux kernel fixes,<br/>Fixes from SOC manufacturers|Upstream Linux kernel fixes<br/>Fixes from SOC manufacturers*|

> [!IMPORTANT]
> - Fixes from SOC manufacturers can be provided for modern (i.e. still vendor supported) devices only. Many devices get these updates for a short period of time only.
> - Fixes from SOC manufacturers are always bound to the Android version of the AXP.OS version (_i.e. if AXP.OS is A13 and there are A14 SOC patches they cannot be applied_).

# Most notable changes

## WIP devices

|Device|State|Comment|
|-|-|-|
|`hotdogb - Regular`|**Testers needed**| Oneplus 7T (hotdogb) - community [request](https://github.com/AXP-OS/issue-tracker/issues/10)|
|`oriole - Regular`|**Testers needed**| Google Pixel 6 (oriole) - community [request](https://github.com/AXP-OS/issue-tracker/issues/12)|
|`xz2c - Regular`|Tests running| Sony XZ2 compact (xz2c) - community [request](https://github.com/AXP-OS/issue-tracker/issues/13)|
|`klte - Slim`|Tests running|Samsung Galaxy S5 (klte) - community [request](https://code.binbash.rocks/AXP.OS-public/issue-tracker/issues/48)|

## [WIP] 2025 - January

> [!IMPORTANT]
> - If you haven't read the Divest EOL statement, please do so: [here](https://github.com/AXP-OS/build/wiki/Changelog#divestos-eol-2024-12-23)
> - Due to this and the massive amount of work this brings the January builds will delay and require manual changes by the user
> - Even though good progress has been made there is still an open issue regarding the Kernel patching process. Due to several open questions the builds will not receive any kernel related patches for January. The current plan is to have them implemented with the February releases.

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2025-01-01](https://source.android.com/docs/security/bulletin/2025-01-01?hl=en) (see above hint why its not **-05**)|
|`AXP.OS`|🪩 introducing AXP.OS [flavors](AOS‐Flavors), i.e. offering a "slim" variant of AXP.OS|
|`AXP.OS`|🪩 replaced deprecated Divest blocklist with [Multi PRO by hagezi](https://github.com/hagezi/dns-blocklists?tab=readme-ov-file#ledger-multi-pro---extended-protection-recommended-)|
|`AXP.OS`|🪩 introducing [AOSmium Browser](https://github.com/AXP-OS/build/wiki/Browser) - The AXP.OS Browser|
|`AXP.OS`|🪩 replaced deprecated Mulch WebView with [AOSmium WebView](https://github.com/AXP-OS/build/wiki/Browser)|
|`AXP.OS`|🪩 removed deprecated Divest F-Droid repositories|
|`AXP.OS`|🪩 removed deprecated Divest Apps (_Support, Mull shim_)|
|`AXP.OS`|🪩 added Cromite as an extra F-Droid repository|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024.12.24](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024.12.24)|
|`AXP.OS`|🎁 _Play Store_ updated to [v44.5.23-23_84452300](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/44.5.23-23_84452300)|
|`AXP.OS`|🎁 _microG_ updated to [v0.3.6.244735](https://github.com/microg/GmsCore/releases/tag/v0.3.6.244735)|
|`AXP.OS`|✨ added: Oneplus 6 - [enchilada](https://github.com/AXP-OS/build/wiki/enchilada)|
|`AXP.OS`|✨ added: Oneplus 6T - **SLIM** [fajita](fajita)|


### :warning: This update requires manual interaction

#### F-Droid

In order to remove the current outdated Divest F-Droid repositories you have to:
1. long press the F-Droid icon
1. choose `App info`
1. choose `Storage & Cache`
1. choose `Clear Storage` (_Cache_ is not enough)
1. open F-Droid and in `Settings` -> `Repositories` check if
   1. the Divest repos are **gone**
   1. the following repos must be there (all _disabled_): `Molly, Molly FOSS, nailyk, Threema, FUTO, Cromite, IzzyOnDroid`

#### Mull Browser

If you have installed the Divest Browser **Mull** it is strongly advised to uninstall it **immediately** as it will not receive any updates and is deprecated.

Besides the _security_ focused [AOSmium](Browser) Browser provided by the AXP.OS project there are other e.g. more _privacy_ focused [alternatives](https://github.com/pluja/awesome-privacy?tab=readme-ov-file#android--ios-1).

### Patches / Reproducible builds

see [here](https://github.com/AXP-OS/build/wiki/Reproducible-builds) for details on reproducible builds

|Device|Manifest & Release date (Regular)|Manifest & Release date (Slim)|
|-|-|-|
|Google Pixel 4a (sunfish)|[2025-01-24_sunfish_a13](https://github.com/AXP-OS/manifest/blob/2025-01-24_sunfish_a13)||
|Google Pixel 6a (bluejay)|[2025-01-24_bluejay_a13](https://github.com/AXP-OS/manifest/blob/2025-01-24_bluejay_a13)||
|Google Pixel 7a (lynx)|[2025-01-24_lynx_a13](https://github.com/AXP-OS/manifest/blob/2025-01-24_lynx_a13)||
|Google Pixel 7 pro (cheetah)|[2025-01-23_cheetah_a13](https://github.com/AXP-OS/manifest/blob/2025-01-23_cheetah_a13)||
|LG G4 (h815)|[2025-01-WIP_h815_a11](https://github.com/AXP-OS/manifest/blob/2025-01-WIP_g4_a11)||
|OnePlus 6 (enchilada)|[2025-01-23_enchilada_a13](https://github.com/AXP-OS/manifest/blob/2025-01-23_enchilada_a13)||
|OnePlus 6T (fajita)|[2025-01-24_fajita_a13](https://github.com/AXP-OS/manifest/blob/2025-01-24_fajita_a13)|[2025-01-25_fajita_a13_slim](https://github.com/AXP-OS/manifest/blob/2025-01-25_fajita_a13_slim)|
|OnePlus 7T pro (hotdog)|[2025-01-24_hotdog_a13](https://github.com/AXP-OS/manifest/blob/2025-01-24_hotdog_a13)||
|Samsung J5 Pro (j5y17lte)|[2025-01-WIP_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2025-01-WIP_j5y17lte_a10)||
|Samsung S5 (klte)|[2025-01-24_klte_a11](https://github.com/AXP-OS/manifest/blob/2025-01-24_klte_a11)||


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
