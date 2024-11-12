# :warning: THIS DEVICE IS BETA :warning: 

This device (and the whole page you are currently reading) is currently in beta phase and so **things might not work properly or completely fail.** In particular this includes the need to reset the device and/or you might **loose any data** during the process.

Ensure you have **a full backup** of all your data and proceed only if you are aware of the risk of data loss and unexpected behavior.

If you would like to help getting this **stable** soon then report any issues found in the [support channel](https://github.com/AXP-OS/build/wiki#support).

# Installation guide: Samsung S5 (klte)

## Support level

verified & tested: **by the AXP community**

Read here about the details/impacts: [click](support-levels)

### Known issues for this device

- DivestOS: [here](https://divestos.org/pages/broken#klte)
- AXP.OS:
    - no Wireguard kernel support (kernel is too old)
    - [issue tracker](https://github.com/AXP-OS/issue-tracker/issues?q=is%3Aissue+label%3Awontfix)

## Firmware

AXP.OS for the Samsung S5 does **not** include any firmware so you need to **manually upgrade** as described . Skipping this step might result in unexpected behavior and problems later on.

Required firmware/bootloader: Android **6.0.1** (divestOS recommendation [here](https://www.androidfilehost.com/?w=files&flid=325192))

- [firmware-guide](https://github.com/AXP-OS/build/wiki/Firmware#samsung---generic)

This step needs to be done only once.

## Install / Upgrade

### recovery

While not recommended you can use any other recovery of course but keep in mind that only the official one is able to verify the AXP.OS OTA signature and is hardened* like the OS itself. **So it is HIGHLY recommended to use the official AXP.OS recovery.**

Download the latest official AXP.OS recovery from here: [leech server](https://leech.binbash.rocks:8008/axp/klte/recovery/)

Flashing the recovery should be done by using _heimdall_ (a tool which is e.g. included in [mAid](https://maid.binbash.rocks/)):

`heimdall flash --RECOVERY recovery.img`

then boot to recovery and follow the next topic.


### installing AXP.OS

- [Install_non-A/B](Installation-on-Non-A‐B-devices)

## Setup AXP.OS

Follow [Setup](Setup)

## Re-locking the bootloader

Supported: **no**

## XDA thread

see [here](https://xdaforums.com/TBD)

## Debugging

`[DEVICE-BOOT-DEBUG-PATH]`: `/cache` (see [Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs))