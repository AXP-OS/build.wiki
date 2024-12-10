## About

Non-A/B devices do **not** have different slots for it's bootloader stack.

## Requirements

1. a recent **recovery image** (see [here](Recovery-images) for options)
1. a PC to load AXP.OS in recovery (OTA is supported once installed)
1. an unlocked bootloader (not part of this guide! use www.google.com to find instructions)

## New to AXP.OS but not on latest vendor firmware (or unsure)

When you are not sure or it is the very first time flashing AXP.OS:

1. flash latest device firmware as described in the device's install section
1. boot into recovery (e.g. by `adb reboot recovery`)
1. flash AXP.OS (e.g. with `adb sideload AXP.OS.zip`)
1. boot into system / AXP.OS

## New to AXP.OS but latest vendor firmware

When you are 100% sure that you're on the latest supported firmware and never flashed AXP.OS before:

 - use your recovery as usual to flash AXP.OS (once) and you're done

## AXP.OS already installed / Upgrade AXP.OS

All AXP.OS releases support OTA (Over The Air) updates so there is no need for manually downloading / flashing once you have AXP.OS running. In case of trouble you can also use the recovery to sideload an update though.

1. always watch the Changelog page for important hints and news
1. always watch the automation channel, too
1. if you don't want to wait for the regular updater check, open Android Settings -> Updater -> 3 dots menu -> Check for updates
1. IMPORTANT: before actually installing you should unhide Magisk if it is currently hidden!*


*) If you don't it is possible that the system gets confused and the Magisk icon disappears after the update. If that happens you have to reboot. If it still does not show up install the official Magisk apk and hide it again. Ensure you remove any leftovers of the previously hidden Magisk (i.e open the App drawer and search for your previously chosen magisk app name)


## Note

_AXP.OS comes with its own recovery so if you **flash** a custom recovery it usually gets overwritten on next update! Even worse if you own a device which does not have a dedicated recovery partition (e.g. the OnePlus 6T) flashing TWRP will remove Magisk and needs to be manually re-flashed afterwards, so causing just trouble at the end._