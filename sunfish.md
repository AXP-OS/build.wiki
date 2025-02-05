# Installation guide: Google Pixel 4a

## Support level

verified & tested: **by the AXP community**

Read here about the details/impacts: [click](support-levels)

### Known issues

- DivestOS: [sunfish](https://divestos.org/pages/broken#sunfish) | [general](https://divestos.org/pages/broken)
- AXP.OS: [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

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

Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This device (sunfish) does **not** print any of these ID's though, nevertheless it has been added here for completeness.

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *sunfish*:

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

#### Regular

~~~
BOOTLOADER minimal ID
        2357DB9E

BOOTLOADER full ID:
        2357DB9EBF8090F9
        908E9BBC0B353CC9
        CA11015AC588001D
        0AB9A80BD8AA5906
~~~

#### Slim

~~~
BOOTLOADER minimal ID
        B49112D3

BOOTLOADER full ID:
        B49112D3DD534A21
        AD3FC088B8977377
        4004899D7B181996
        15E6F074099EA3E0
~~~

## XDA thread

see [here](https://xdaforums.com/t/rom-a13-official-microg-hardened-sunfish-axp-os-20.4651368/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))