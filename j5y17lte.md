# Installation guide: Samsung J5 - 2017 (j5y17lte)

## Support level

verified & tested: **by the AXP team**

Read here about the details/impacts: [click](support-levels)

## Firmware

AXP.OS for the Samsung J5 does **not** include any firmware so you need to **manually upgrade** as described . Skipping this step might result in unexpected behavior and problems later on.

- [firmware-guide](https://github.com/AXP-OS/build/wiki/Firmware#samsung-sm-j530f-j5y17lte)

This step needs to be done only once.

## Install / Upgrade

### recovery

While not recommended you can use any other recovery of course but keep in mind that only the official one is able to verify the AXP.OS OTA signature and is hardened* like the OS itself. **So it is HIGHLY recommended to use the official AXP.OS recovery.**

Download the latest official AXP.OS recovery from here: [leech server](https://leech.binbash.rocks:8008/axp/j5y17lte/recovery/)

Flashing the recovery should be done by using _heimdall_ (a tool which is e.g. included in [mAid](https://maid.binbash.rocks/)):

`heimdall flash --RECOVERY recovery.img`

then boot to recovery and follow the next topic.

*) _note: the hardened recovery by AXP.OS for the J5 includes all security patches and hardening as the OS except for being permissive. exploiting this recovery is not easy though as the only attack surface is the OTA or sideload mechanism (i.e. those must have vulnerabilities and then an attacker still might require additional vulns to get any further). In any case it is WAY more secure then using TWRP or any other custom recovery._

### installing AXP.OS

- [Install_non-A/B](Installation-on-Non-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **no**

## XDA thread

see [here](https://xdaforums.com/t/rom-a10-official-microg-hardened-j5y17lte-axp-os-17-1.4644557/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/cache` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))