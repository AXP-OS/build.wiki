# :warning:  WIP / UNFINISHED :warning: 

the whole implementation is currently WIP so might change anytime or has issues atm

Note: while ramping up this big change not all devices will be covered in the June update 

# About

DivestOS patches kernels and android code in a "kind of" transparent manner. That means you can find all _patch files_ ([^kernel_patches] + [^android_patches]) which will be applied but it is not very easy to follow these (as you can easily see when going through the massive amount of patches).

Kernel patches will be applied by its _name/hash_ ([^scripts]) but you won't see the _resulting change **within** the kernel **code sources**_ anywhere.

Android patches will be applied as they can be found in [^android_patches] and again you won't see the _resulting change **within** the android **code sources**_ anywhere.

This makes it **impossible** to create 1:1 reproducible builds as patches might or might not apply _differently_ on any next run but not just that: investigating changes is very hard, too. For this you would need to check every single patch file (without the help of git) and going through all these single files etc. 

# AXP.OS setup

 In order to improve this AXP.OS changed a few things to make reproducible builds possible:
 - any kernel used by AXP.OS has been forked
 - any LOS/AOSP source repo which gets patched has been added to the AXP.OS org
 - instead of using _git apply_ (as in the DivestOS patch process) AXP.OS uses _git am_ to keep a valid history of these patches with a fallback to use the `patch` command on errors (also improves the patching process itself)

# Patching process

For every(!) patch process run all repositories where a change has been detected:

- will be uploaded to the AXP.OS org
- a branch `upstream_a<Android-Version>` will be uploaded which contains the untouched base for that repo (i.e origin & untouched LOS/AOSP)
- a tag `YYYY-MM-DD_<device>_a<Android-version>` will be added which contains all changes from the untouched base
- a manifest file in the [manifest repo](https://github.com/AXP-OS/manifest) will be created `axp_cicd.xml.repr` containing all tag names for that unique combination of `device + model + patch-date`

All this has been implemented via the Ansible build [automation](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/tasks) which is used to sync, build and patch any AXP.OS build.

This approach allows to get full insights into _what_ has changed and _why_ but also making any AXP.OS build 99%* _reproducible_ by using a specific **manifest** for an unique combination of `device + model + patch-date`.

_(*) see the "Final note" topic_

# Usage examples

## Compare/View changes

Whenever the patcher runs a new unique tag in the following format will be created: `YYYY-MM-DD_<device>_a<Android-version>`, e.g. `2024-05-15_j5y17lte_a10`. When selecting the tag on the kernel repo (e.g. [2024-05-15-dos.p444](https://github.com/AXP-OS/android_kernel_samsung_exynos7870/tree/2024-05-15-dos.p444)) you will see all changes up to this tag. 

 While AXP.OS uses the main branch during its OS builds you can easily identify the used tag by its date to review the changes or create a reproducible build.

 Last but not least you can also compare changes between patch tags now, e.g. https://github.com/AXP-OS/android_kernel_samsung_exynos7870/compare/2024-05-15-dos.p443..2024-05-24-dos.p456 .

## Setup for a reproducible build

### Automatic (recommended)

1. setup your build environment: https://github.com/AXP-OS/build/wiki/build
2. ensure you set these ansible override variables (in the Semaphore device "environment"):
   - `git_repo_main_manifests: "https://github.com/AXP-OS/manifest.git"`
   - `git_repo_main_branch: "<REPLACE-WITH_TAG-NAME>"`
   - `clean_basic: True`
   - `clean_out: True`
   - `reset_git: True`
3. start the Semaphore task to create the build for that specific tag

### Manual

This is mainly meant as a _**fallback**_ option only. The recommended approach is using the regular AXP.OS automation setup above instead.

1. init the reproducible manifest:
```
mkdir axp-rpr
cd axp-rpr
repo init -u https://github.com/AXP-OS/manifest.git -b refs/tags/<REPLACE-WITH_TAG-NAME> -m axp.xml --git-lfs
repo sync
```
2. adjust the build script to your setup (check ALL paths and replace if needed):
```
vim .repo/manifests/build_<REPLACE-WITH_target_model>_<REPLACE-WITH-_android_shortversion>_axp.sh
```
3. start the build:
```
time .repo/manifests/build_<REPLACE-WITH_target_model>_<REPLACE-WITH-_android_shortversion>_axp.sh
```

Full example for the Google Pixel 7a (lynx):
```
mkdir axp-rpr
cd axp-rpr
repo init -u https://github.com/AXP-OS/manifest.git -b refs/tags/2024-06-20_lynx_a13 -m axp.xml --git-lfs
repo sync
time .repo/manifests/build_lynx_a13_axp.sh
```

# Final note

as all this is quite new and has a tons of dependencies it might be not 100% finished at the time of writing and if you encounter any issues when creating a reproducible build let us know please!

Current known issues:
- missing `vendor/divested` (reason: this is not a repo on its own but created by DivestOS during the patch process)
- manifest does not contain valid `android_hardware_qcom_XXX` entries which results in incomplete parts for any of these

[^scripts]: https://github.com/Divested-Mobile/DivestOS-Build/tree/master/Scripts/LineageOS-20.0/CVE_Patchers
[^kernel_patches]: https://gitlab.com/divested-mobile/kernel_patches
[^android_patches]: https://github.com/Divested-Mobile/DivestOS-Build/tree/master/Patches