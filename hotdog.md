# Installation guide: Oneplus 7T Pro

## Support level

verified & tested: **by the AXP team**

Read here about the details/impacts: [click](support-levels)

### Known issues

- DivestOS: [hotdog](https://divestos.org/pages/broken#op7-common) | [general](https://divestos.org/pages/broken)
- AXP.OS: [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

## Firmware

AXP.OS for the OnePlus 7T pro includes latest bootloader and modem firmware so there is no need to do anything but flashing AXP.OS.

## Install / Upgrade

See: [Install_A/B](Installation-on-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **no** (not anymore)

While it was possible in [earlier firmware releases](https://calyxos.org/news/2022/07/06/oneplus-android-12-relock-issue/) they (OnePlus/OPPO) half-removed the ability to re-lock the bootloader. That means: you can still flash a custom AVB key but it will not get respected anymore. The mentioned steps in that linked blog post have all been tested by me and none of them are either working or sufficient. AXP.OS comes (like divest) with the latest firmware and so cannot be locked anymore.

Additionally even though the device is in unlocked state the boot process completely hide that fact from the user (i.e no warning etc anymore on boot). This is a bug but we cannot do anything here as the bootloader is closed source.

## XDA thread

see [here](https://xdaforums.com/t/rom-a13-official-microg-hardened-hotdog-axp-os-20-0.4625525/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/metadata` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))