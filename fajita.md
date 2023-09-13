# Installation guide: Oneplus 6T

## Firmware

AXP.OS for the OnePlus 6T includes the latest available bootloader and modem firmware so there is no need to do anything but flashing AXP.OS.

## Requirements

1. any recent custom recovery -> recommended: TWRP
1. a PC to push AXP.OS to recovery (OTA is supported once installed)

## Install / Upgrade

The OnePlus 6T is a A/B device so has different slots for it's bootloader stack for easier recovery in case of boot errors. As AXP.OS comes with the latest official OnePlus firmware included it is required to flash AXP.OS twice (once for each slot) at the very first time. Any later flashes (OTA or manually) can be simply flashed once. If you are unsure about what firmware you have it never hurts to flash it twice.

### New to AXP.OS but latest OnePlus firmware

When you are on the latest supported firmware and never flashed AXP.OS before:
 - use your recovery as usual to flash AXP.OS

### AXP.OS already installed

- use OTA or the recovery (`adb sideload AXP.OS.zip`) as usual to flash AXP.OS

### New to AXP.OS but not on latest OnePlus firmware / or unsure about it

When you are not sure or it is the very first time flashing AXP.OS:

1. flash AXP.OS (`adb sideload AXP.OS.zip`), do not boot
1. reboot into recovery again
1. flash AXP.OS again (`adb sideload AXP.OS.zip`)

### TWRP / custom recovery

AXP.OS comes with a restricted and limited recovery which ensures no one can tamper with your device (as far as possible - as the bootloader cannot be locked anymore on latest OnePlus firmware). Sometimes it is required to boot into a more advanced recovery and while not supported you can use the following TWRP build:

- [Download](https://leech.binbash.rocks:8008/TWRP/fajita/)
- Usage: `fastboot boot twrp.img`

**Note: AXP.OS comes with its own recovery so if you _flash_ a custom recovery it gets overwritten on next update.**

## Setup AXP.OS

Follow [Setup](Setup)