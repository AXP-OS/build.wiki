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

### Kernel patches

|Device|Tag|
|-|-|
|Google Pixel 4a (sunfish)|[2024-05-27-dos.p217](https://github.com/AXP-OS/android_kernel_google_msm-4.14/tree/2024-05-27-dos.p217)|
|Google Pixel 6a (bluejay)<br/>Google Pixel 7a (lynx)<br/>Google Pixel 7 pro (cheetah)|[2024-05-27-dos.p646](https://github.com/AXP-OS/android_kernel_google_gs201/tree/2024-05-27-dos.p646)|
|OnePlus 6T (fajita)|[2024-05-27-dos.p273](https://github.com/AXP-OS/android_kernel_oneplus_sdm845/tree/2024-05-27-dos.p273)|
|OnePlus 7T (hotdogb)<br/>OnePlus 7T pro (hotdog)|[2024-05-27-dos.p826](https://github.com/AXP-OS/android_kernel_oneplus_sm8150/tree/2024-05-27-dos.p826)|
|Samsung J5 Pro (j5y17lte)|[2024-05-27-dos.p519](https://github.com/AXP-OS/android_kernel_samsung_exynos7870/tree/2024-05-27-dos.p519)|

> [!IMPORTANT]
> *) DivestOS patches the kernel code which is "kind of" transparent. That means you can find _patch files_ ([^patches]) which will be applied by its _name/hash_ ([^scripts]) but you won't see the _resulting change **within** the kernel **code sources**_ anywhere.
This makes it **impossible** to create 1:1 reproducible builds as patches might or might not apply _differently_ on next run but not just that: investigating changes is not easily possible, too. For this you would need to check every single patch file (without the help of git). 
>
> In order to improve this AXP.OS started to fork any kernel used by AXP.OS from LineageOS (while keeping it in _in-sync_ via [CI/CD](https://github.com/AXP-OS/.github/blob/main/.github/workflows/sync_upstream.yml)) and applying the DivestOS CVE patcher on top of it. Instead of using _git apply_ (as in DivestOS) AXP.OS uses _git am_ to keep the whole history of these patches with a fallback to use the `patch` command if needed.
>
> All this has been implemented via Gitea actions ([^gitea-ci] <- requires an account) instead of Github actions for better handling on our site.
>
> This approach allows to get full insights into _what_ has changed and _why_ but also making a kernel build 100% _reproducible_ by using a specific **git tag**.
Whenever the patcher runs a new unique tag in the following format will be created: `YYYY-MM-DD-dos.p???`, e.g. `2024-05-15-dos.p443` where `p???` is the number of applied patches. When selecting the tag on the kernel repo (e.g. [2024-05-15-dos.p444](https://github.com/AXP-OS/android_kernel_samsung_exynos7870/tree/2024-05-15-dos.p444)) you will see all changes up to this tag. 
>
> While AXP.OS uses the tag `latest` during its OS builds you can easily identify the used tag by its date to review the changes.
>
> Last but not least you can also compare changes between patch tags now, e.g. https://github.com/AXP-OS/android_kernel_samsung_exynos7870/compare/2024-05-15-dos.p443..2024-05-24-dos.p456 .
> 
> _Note: the same problem applies to ASB (Android Security Bulletin) patches which are applied the same way by DivestOS and as with the kernel situation in DivestOS you cannot guarantee 100% reproducible builds nor inspect changes easily. AXP.OS is working on applying the approach above on the whole code base - which will take more time to complete though..._

[^scripts]: https://github.com/Divested-Mobile/DivestOS-Build/tree/master/Scripts/LineageOS-20.0/CVE_Patchers
[^patches]: https://gitlab.com/divested-mobile/kernel_patches
[^gitea-ci]: https://code.binbash.rocks:8443/AXP.OS/actions/src/branch/main/.gitea/workflows/patch_kernels.yaml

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
