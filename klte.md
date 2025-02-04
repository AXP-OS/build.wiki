# Installation guide: Samsung S5 (klte)

## Overview

### Flavors

The following [flavors](AOS‐Flavors) are available for this device. If there is a flavor missing you can request it via a [FR request](https://code.binbash.rocks/AXP.OS-public/issue-tracker/issues/new/choose).

- [x] Regular
- [x] Slim

If you want to switch between flavors you have to follow [flavors](AOS‐Flavors).

## Support level

verified & tested: **by the [AXP community](support-levels#by-the-axp-community)**

### Known issues for this device

- this device is a _LowMem_ device ([description](https://github.com/AXP-OS/build/wiki/Frequently-Asked-Questions#what-changes-does-low_ram-mode-incur), [details](https://github.com/AXP-OS/build/blob/axp/Misc/Features/Low_RAM.txt))
- **no** Wireguard _kernel module_ support (kernel is too old) - does not affect the _userspace_ backend
- General [Known Issues](Known-Issues)
    - Specific for [klte](Known-Issues#klte-and-maybe-hlte)
- Issue tracker [won't fix](https://code.binbash.rocks/AXP.OS-public/issue-tracker/issues?type=all&state=closed&labels=36)

## Firmware

AXP.OS for the Samsung S5 does **not** include any firmware so you need to **manually upgrade** as described . Skipping this step might result in unexpected behavior and problems later on.

Required firmware/bootloader: Android **6.0.1** (recommendation [here](https://www.androidfilehost.com/?w=files&flid=325192))

- [firmware-guide](Firmware#samsung---generic)

This step needs to be done only once.

## Install / Upgrade

### recovery

While not recommended you can use any other recovery of course but keep in mind that only the official one is able to verify the AXP.OS OTA signature and is hardened* like the OS itself. **So it is HIGHLY recommended to use the official AXP.OS recovery.**

Download the latest official AXP.OS recovery from here: [leech server](https://leech.binbash.rocks:8008/axp/klte/recovery/)

Flashing the recovery should be done by using _heimdall_ (a tool which is e.g. included in [mAid](https://maid.binbash.rocks/)):

`heimdall flash --RECOVERY recovery.img`

then boot to recovery and follow the next topic.


### installing AXP.OS

- [Install_non-A/B](Installation-on-Non-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **no**

## XDA thread

see [here](https://xdaforums.com/t/rom-a11-official-microg-hardened-klte-axp-os-18-1.4703947/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/cache` (see [Logs](Grab-Logs))