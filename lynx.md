# Installation guide: Google Pixel 7a

:warning: THIS DEVICE IS CURRENTLY IN EARLY BETA STATE :warning:

That means things might not work at all or not properly, use at your own risk


## Firmware

AXP.OS for the Google Pixel 7a includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

## Install / Upgrade

See: [Install on Pixel](Installation-on-Pixel-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **unknown** (untested)

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *lynx*:

~~~
BOOTLOADER minimal ID                                                                                                                                                                                                                                                                                                                                       
        45000208                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                                                                                            
BOOTLOADER full ID:                                                                                                                                                                                                                                                                                                                                         
        45000208280357DD                                                                                                                                                                                                                                                                                                                                    
        B6431F978E828EF2                                                                                                                                                                                                                                                                                                                                    
        2375BB6C69FB7342                                                                                                                                                                                                                                                                                                                                    
        3E0D2082C239DA85
~~~

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

## XDA thread

see [here](https://xdaforums.com/t/TBD)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))