# Flavors

"_Flavors_" are different variants of AXP.OS which came up with the EOL of Divest which AXP.OS was based on up to the end of 2024.

The differences are described here: [Features](Features)

## Switching between flavors

### Supported

Switching between flavors requires a factory reset.


### Unsupported

Switching between flavors without factory reset (i.e. keeping all user data and apps) is technically possible while totally unsupported. In order to achieve this you would need to use a different recovery (e.g. TWRP or the recovery of the flavor you want to install).
When your device supports bootloader re-locking and you currently have your bootloader locked you HAVE TO unlock and so factory reset as flavors have different signing keys.

A non-exclusive list of things which can happen if you ignore all warnings:
- soft brick
- hard brick
- unusual high battery drain
- App FC's (Force Closes)

### Bootloader unlocked

When your bootloader is not locked:

- boot a custom recovery (see the "_**Install / Upgrade**_" topic from AXP.OS device's guide)
- or boot / flash the AXP.OS recovery of the flavor you _are about to install_ , then adb sideload the wanted flavor from there

**In any case:**
- Factory reset / Format data while in recovery before booting

### Bootloader locked

1. unlock the bootloader (if locked)
1. flash the flavor's AVB key
1. flash the flavor as written in [Bootloader-unlocked](AOS-Flavors#Bootloader-unlocked) above
1. check if it boots and is the right version
1. re-lock the bootloader (see the "_**Re-locking the bootloader**_" topic from AXP.OS device's guide)