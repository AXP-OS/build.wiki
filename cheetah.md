# Installation guide: Google Pixel 7 Pro

## Support level

verified & tested: **by the AXP team**

Read here about the details/impacts: [click](support-levels)

### Known issues

- DivestOS: [cheetah](https://divestos.org/pages/broken#cheetah) | [general](https://divestos.org/pages/broken)
- AXP.OS: [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

## Firmware

AXP.OS for the Google Pixel 7 Pro includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

## Install / Upgrade

See: [Install on Pixel](Installation-on-Pixel-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **yes** (tested)

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *cheetah*:

~~~
BOOTLOADER minimal ID                                                                                                                                                                                                                                                                                                                                       
        6F32410F                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                                                                                            
BOOTLOADER full ID:                                                                                                                                                                                                                                                                                                                                         
        6F32410F17EF997F                                                                                                                                                                                                                                                                                                                                    
        1E2978C318FDFA64                                                                                                                                                                                                                                                                                                                                    
        27A01ABA881492E4                                                                                                                                                                                                                                                                                                                                    
        B58E949DEA01F4A7 
~~~

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

## XDA thread

see [here](https://xdaforums.com/t/rom-a13-official-microg-hardened-cheetah-axp-os-20-0.4668457/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))