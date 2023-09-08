# W I P

This guide describes roughly how to bring-up a new device for AXP.OS.

# Requirements

There must be an official LineageOS build or/and an official DivestOS build. You can still proceed but there is no guarantee that your build becomes official without. If unsure ask first.

# Device

## update AXP.OS manifest

add all device, common, firmware etc in: https://github.com/AXP-OS/manifest

## initialize vendor AXP.OS

add the following into any the new device's `<device>.mk`:

```
# enable AXP.OS vendor
$(call inherit-product, vendor/axp/config/common.mk)
```

## remove extendrom inclusions

Check that you have no [extendrom](https://github.com/sfX-android/android_vendor_extendrom) inclusions anywhere. E.g. search for it like:

`grep -r "extendrom" device/`

AXP.OS includes extendrom by default so this would conflict with any manual inclusions.

## extract and push vendor/firmware

1. extract the latest vendor OTA (e.g. by [ROME](https://code.binbash.rocks:8443/mAid/android_rome))
1. ensure you have access to the [vendor_firmware repo](https://code.binbash.rocks:8443/AXP.OS/vendor_firmware). it is **not public** but you will be able to access it once you setup or linked your (e.g. github/gitlab) account and so logged in.
1. add all required (which highly depends on the device) firmware files (bootloader + firmware / modem) to LFS:
    - `cd vendor/firmware/<model>`
    - `git lfs install` (this is a one-time thing per user)
    - `git lfs track "*.img"`
    - `git add .gitattributes`
    - `git add *.img`
1. copy `Android.mk`, `AndroidBoardVendor.mk` and `0SOURCE` from any of the existing ones (e.g. hotdog)
1. adjust all files according to the device and img files you extracted and add the exact OTA identifier to `0SOURCE`


## boot permissive

1. set `axp_allow_permissive: true` in your semaphore/ansible environment. This will remove the restriction where selinux cannot be set to permissive. You can also do this step without semaphore/ansible by implementing [this step](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/tasks/selinux_permissive.yml) manually.
1. add `androidboot.selinux=permissive` to the `BOARD_KERNEL_CMDLINE` of your `BoardConfig.mk`
1. lunch / breakfast your device as `userdebug` or `eng` to allow the cmdline flag to load

keep in mind that official devices must be **enforcing**, so you need to solve all _needed_ denials **correctly** (i.e. not opening too much or the wrong way).

## find permission denials

To find missing permissions when bringing up a new device, enable transitional log mode:

`ro.control_privapp_permissions=log`

source and details: [here](https://source.android.com/docs/core/permissions/perms-allowlist#finding-missing-permissions)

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