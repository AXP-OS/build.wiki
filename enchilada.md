# Installation guide: Oneplus 6

# :warning: THIS DEVICE IS IN BETA :warning: 

This device (and the whole page you are currently reading) is currently in beta phase and so **things might not work properly or completely fail.** In particular this includes the need to reset the device and/or you might **loose any data** during the process.

Ensure you have **a full backup** of all your data and proceed only if you are aware of the risk of data loss and unexpected behavior.

If you would like to help getting this **stable** soon then report any issues found in the [support channel](https://github.com/AXP-OS/build/wiki#support).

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

Supported: **yes, untested** :warning: 

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *enchilada*:

~~~
TBD
~~~

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

## XDA thread

see [here](TBD)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))