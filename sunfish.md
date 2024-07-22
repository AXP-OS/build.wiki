# Installation guide: Google Pixel 4a

## Support level

verified & tested: **by the AXP community**

That means:
- AXP.OS was successfully build on the AXP infrastructure and its build systems
- AXP.OS apps and the OS are properly signed with AXP keys and can therefore be verified as with regular AXP builds
- the AXP.OS team cannot test or verify or guarantee functionality of the OS, apps or any promoted features
- the whole state (including bootloader lock where applicable) is based on user reports
- limited support might apply as there is no way to re-produce issues (bug reports can still be opened though)

## Firmware

AXP.OS for the Google Pixel 4a includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

## Install / Upgrade

See: [Install on Pixel](Installation-on-Pixel-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **yes**

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *sunfish*:

~~~
BOOTLOADER minimal ID
        2357DB9E

BOOTLOADER full ID:
        2357DB9EBF8090F9
        908E9BBC0B353CC9
        CA11015AC588001D
        0AB9A80BD8AA5906
~~~

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

## XDA thread

see [here](https://xdaforums.com/t/rom-a13-official-microg-hardened-sunfish-axp-os-20.4651368/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))