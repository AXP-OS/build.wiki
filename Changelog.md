# About

This lists the **most notable** changes in AXP.OS since January 2024.<br/>
Older changes can be reviewed [here](https://github.com/AXP-OS/build/commits/axp/) and [here](https://divestos.org/pages/news).

- 🪩 = OS change
- 🎁 = app update/change
- 💡 = general info
- ✨ = new device


## WIP: 2024 - June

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
|`AXP.OS`|🎁 _AuroraStore_ updated to [v4.5.1](https://gitlab.com/AuroraOSS/AuroraStore/blob/HEAD/CHANGELOG)|
|`AXP.OS`|🎁 _AuroraServices_ _**REMOVED**_ as it is now [deprecated](https://gitlab.com/AuroraOSS/AuroraStore/-/issues/967) and will stop working with v4.5.0|
|`AXP.OS`|🎁 _microG_ updated to [v0.3.2.240913](https://github.com/microg/GmsCore/releases/tag/v0.3.2.240913)|
|`AXP.OS`|🎁 _Play Store_ updated to [v41.0.28-23_84102800](https://github.com/AXP-OS/packages_apps_phonesky/releases/tag/41.0.28-23_84102800)|
|`AXP.OS`|💡 AXP.OS _changelog_ added (this page) and set in Updater and release info|
|`AXP.OS`|💡 All _kernels_ have been forked for reproducible builds and showing patching results via git* 💡|
|`AXP.OS`|💡 Any _origin repository_ (LOS/AOSP) which has been patched got forked for reproducible builds and showing patching results via git* 💡|
|`AXP.OS`|✨ device added: [lynx](https://github.com/AXP-OS/build/wiki/lynx)|

### Patches / Reproducible builds

|Device|Manifest|
|-|-|
|Google Pixel 4a (sunfish)||
|Google Pixel 6a (bluejay)||
|Google Pixel 7a (lynx)||
|Google Pixel 7 pro (cheetah)||
|OnePlus 6T (fajita)||
|OnePlus 7T (hotdogb)||
|OnePlus 7T pro (hotdog)||
|Samsung J5 Pro (j5y17lte)|[2024-06-19_j5y17lte_a10](https://github.com/AXP-OS/manifest/blob/2024-06-19_j5y17lte_a10/axp_cicd.xml.repr)|

> [!IMPORTANT]
> *) DivestOS patches the kernel code which is "kind of" transparent. That means you can find _patch files_ ([^patches]) which will be applied by its _name/hash_ ([^scripts]) but you won't see the _resulting change **within** the kernel **code sources**_ anywhere.
This makes it **impossible** to create 1:1 reproducible builds as patches might or might not apply _differently_ on next run but not just that: investigating changes is not easily possible, too. For this you would need to check every single patch file (without the help of git). 
>
> In order to improve this AXP.OS:
> - forks any kernel used by AXP.OS
> - forks any LOS/AOSP source repo which gets patched
> - instead of using _git apply_ (as in DivestOS) AXP.OS uses _git am_ to keep the whole history of these patches with a fallback to use the `patch` command if needed
>
> All this has been implemented via the Ansible build [automation](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/tasks) which is used to sync, build and patch any AXP.OS build.
>
> This approach allows to get full insights into _what_ has changed and _why_ but also making any AXP.OS build 100% _reproducible_ by using a specific **manifest**.
Whenever the patcher runs a new unique tag in the following format will be created: `YYYY-MM-DD_<device>_a<Android-version>`, e.g. `2024-05-15_j5y17lte_a10`. When selecting the tag on the kernel repo (e.g. [2024-05-15-dos.p444](https://github.com/AXP-OS/android_kernel_samsung_exynos7870/tree/2024-05-15-dos.p444)) you will see all changes up to this tag. 
>
> While AXP.OS uses the main branch during its OS builds you can easily identify the used tag by its date to review the changes or create a reproducible build.
>
> Last but not least you can also compare changes between patch tags now, e.g. https://github.com/AXP-OS/android_kernel_samsung_exynos7870/compare/2024-05-15-dos.p443..2024-05-24-dos.p456 .
>
> Note: as this is quite new and was a lot of work it might be not 100% finished at the time of writing and if you encounter any issues when creating a reproducible build let us know please!

[^scripts]: https://github.com/Divested-Mobile/DivestOS-Build/tree/master/Scripts/LineageOS-20.0/CVE_Patchers
[^patches]: https://gitlab.com/divested-mobile/kernel_patches

## 2024 - May

postponed due to heavy internal restructuring

## 2024 - April

|Section|Comment|
|-|-|
|`ASB patch level`|🪩 [2024-04-05](https://divestos.org/pages/patch_counts)|
|`DivestOS`|🪩 [Changelog](https://divestos.org/pages/news#2024-04)|
|`AXP.OS`|🎁 _OpenEUICC_ updated to [v2024-04-18](https://github.com/AXP-OS/packages_apps_OpenEUICC/releases/tag/2024-04-18) and added to supported devices|
|`AXP.OS`|🎁 _AuroraStore_ updated to [v4.4.3](https://gitlab.com/AuroraOSS/AuroraStore/blob/HEAD/CHANGELOG)|
|`AXP.OS`|✨ devices added: [bluejay](https://github.com/AXP-OS/build/wiki/bluejay), [cheetah](https://github.com/AXP-OS/build/wiki/cheetah)|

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
|`AXP.OS`|✨ device added: [sunfish](https://github.com/AXP-OS/build/wiki/sunfish)|

## 2023

Older changes can be reviewed [here](https://github.com/AXP-OS/build/commits/axp/) and [here](https://divestos.org/pages/news).
