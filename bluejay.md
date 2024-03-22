# Installation guide: Google Pixel 6a

## Firmware

AXP.OS for the Google Pixel 6a includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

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

Here are both ones for *bluejay*:

~~~
BOOTLOADER minimal ID                                                                                                                                                                                                                                                                                                                                       
        DCC2B034                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                                                                                            
BOOTLOADER full ID:                                                                                                                                                                                                                                                                                                                                         
        DCC2B034D31E43C0                                                                                                                                                                                                                                                                                                                                    
        7F035722CEC367EC                                                                                                                                                                                                                                                                                                                                    
        AC5A84547F5717D5                                                                                                                                                                                                                                                                                                                                    
        52C1D227783F395C 
~~~

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

## XDA thread

see [here](TBD)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))