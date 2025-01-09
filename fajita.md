# Installation guide: Oneplus 6T

## Support level

verified & tested: **by the AXP team**

Read here about the details/impacts: [click](support-levels)

### Known issues

- DivestOS: [fajita](https://divestos.org/pages/broken#op6-common) | [general](https://divestos.org/pages/broken)
- AXP.OS: [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

## Firmware

AXP.OS for the OnePlus 6T includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS - at least if you carefully follow the Install guide in the next topic.

## Install / Upgrade

See: [Install_A/B](Installation-on-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **yes** 
<br/>(_since AXP.OS-20.0-**20230927** - ensure you have at least this version installed_)

Follow [Bootloader-Lock](Bootloader-Lock) to lock your device.

### Fingerprint information

On boot you will see a fingerprint or "ID" which ensures the AVB signing key used is trusted.
<br/>Some devices print a [minimal ID of 8 chars](https://source.android.com/docs/security/features/verifiedboot/boot-flow#locked-devices-with-custom-root-of-trust), while others print the whole digest. For more details and example pictures see [here](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

This fingerprint is unique for each device AXP.OS build for but won't change during updates (without a notice at least).

Here are both ones for *fajita*.

_**If you see a different ID during boot you should immediately request [support](https://github.com/AXP-OS/build/wiki#support) and stop using the device!**_

#### Regular build

```
BOOTLOADER minimal ID
        D2F1C2BF

BOOTLOADER full ID:
        D2F1C2BFE54C5952
        C85AD14082122EB2
        DFD99615D390050C
        DFA799F625681731
```

#### SLIM build

```
BOOTLOADER minimal ID                                                                                                                                                                                                                                                                                                                                       
        C8EF5154                                                                                                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                                                                                                            
BOOTLOADER full ID:                                                                                                                                                                                                                                                                                                                                         
        C8EF5154E9AE5440                                                                                                                                                                                                                                                                                                                                    
        357F2A2A9428CC57                                                                                                                                                                                                                                                                                                                                    
        431645033AA00CB8                                                                                                                                                                                                                                                                                                                                    
        C5B81955AC658B71
```

## XDA thread

see [here](https://xdaforums.com/t/rom-a13-official-microg-hardened-fajita-axp-os-20.4631539/)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/mnt/vendor/persist` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))