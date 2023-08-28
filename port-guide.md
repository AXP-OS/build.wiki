# W I P

This guide describes roughly how to bring-up a new device for AXP.OS.

# Requirements

There must be an official LineageOS build or/and an official DivestOS build. You can still proceed but there is no guarantee that your build becomes official without. If unsure ask first.

# General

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

## axp / common

1. create a new template in [https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/templates](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/templates) 
1. name it `divested.vars.<device-codename>.j2` (e.g. `divested.vars.hotdog.j2`)
1. copy the content from another device, e.g. from [hotdog](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/templates/divested.vars.hotdog.j2). Note: it is fully ok if it contains just the comments block as it acts as an override for the defaults only.