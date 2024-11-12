# Installation guide: Sony Xperia XZ2 Compact (xz2c)

# :warning: BETA :warning: 

This version is currently in beta phase and so things might not work properly.
Ensure you have a backup of all your data and proceed only if you are aware of the risk of data loss and unexpected behavior.

If you would like to help getting this stable soon then report any issues found in the [support chan](https://github.com/AXP-OS/build/wiki#support).

## Support level

verified & tested: **by the AXP community**

Read here about the details/impacts: [click](support-levels)

### Known issues

- DivestOS: [xz2c](https://divestos.org/pages/broken#xz2c) | [general](https://divestos.org/pages/broken)
- AXP.OS: [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

## Firmware

AXP.OS for the Sony Xperia XZ2 Compact does **not** include any firmware so you need to **manually upgrade** as described . Skipping this step might result in unexpected behavior and problems later on.

- [firmware-guide](https://github.com/AXP-OS/build/wiki/Firmware#sony-xperia-xz2-compact-xz2c)

This step needs to be done only once.

## Install / Upgrade

### installing AXP.OS

See: [Install_A/B](Installation-on-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **!! UNKNOWN !!**

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device (again this is not tested nor known to work at all on this device! you are alone here and doing that on your own risk!)

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for your device:

~~~
BOOTLOADER minimal ID
        F0C96BB5

BOOTLOADER full ID:
        F0C96BB5DA92C431
        9AF4342BD78F42B0
        A2BEBF994BD522D2
        4CE56D14469905D7
~~~

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_


## XDA thread

see [here](https://xdaforums.com/TBD)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/cache` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))