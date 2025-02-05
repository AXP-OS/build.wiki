# Installation guide: Oneplus 6

## Support level

verified & tested: **by the AXP community**

Read here about the details/impacts: [click](support-levels)

### Known issues

- DivestOS: [enchilada](https://divestos.org/pages/broken#op6-common) | [general](https://divestos.org/pages/broken)
- AXP.OS: [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

## Firmware

AXP.OS for this device includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

## Install / Upgrade

See: [Install_A/B](Installation-on-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **yes** (tested: only on _Regular_ flavor)

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *enchilada*:

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

#### Regular

~~~
BOOTLOADER minimal ID
        3026966C

BOOTLOADER full ID:
        3026966C854EB5EB
        2D1CF437BA2F38A0
        657F8DE88A1751E7
        B73D9BA0B28D6196
~~~

#### Slim

```
BOOTLOADER minimal ID
        8EDD5AEB

BOOTLOADER full ID:
        8EDD5AEB8F28BC9B
        5FA947A871985F71
        3A710980D2B7C6C7
        8259171B4B82282F
```

## XDA thread

see [here](https://xdaforums.com/t/rom-a13-official-microg-hardened-enchilada-axp-os-20-0.4711844/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))