# Flavors

"_Flavors_" are different variants of AXP.OS which came up with the EOL of Divest which AXP.OS was based on up to the end of 2024.

The differences are described here: [Features](Features)

## Switching between flavors

### Supported

Switching between flavors require a **factory reset**. This is the only way to ensure there are no left-overs and glitches.

1. _When your device bootloader is locked:_ unlock it (as this will factory reset, skip the next step)
1. boot into recovery and format data/factory reset
1. grab the recovery/boot image from the _other_ flavor ([Recovery Images](https://github.com/AXP-OS/build/wiki/Recovery-images))<br/>(e.g. if you want to go `Slim -> Regular` then get the _Regular_ one)
1. flash the _other_ flavor recovery/boot image in fastboot (e.g. `fastboot flash recovery AXP.OS-18.1-20250124-RECOVERY-klte.img`)
1. boot into recovery and follow the _**Install / Upgrade**_" topic from AXP.OS device's guide, ensure you flash to BOTH slots!
1. let it boot, verify everything is working as it should and verify its the wanted flavor in Android settings
1. once you are happy and if you want to re-lock your bootloader: see the "_**Re-locking the bootloader**_" topic from AXP.OS device's guide

### Unsupported

Switching between flavors _without_ a factory reset (i.e. keeping all user data and apps) is technically possible while totally unsupported. In order to achieve this you would need to use a different recovery (i.e. the recovery image of the flavor you want to install).

When your device supports bootloader re-locking and you currently have your bootloader locked you HAVE TO unlock and so factory reset as flavors have **different signing keys**.

A non-exclusive list of things which can happen if you ignore all warnings:
- soft brick
- hard brick
- unusual high battery drain
- App FC's (Force Closes)
