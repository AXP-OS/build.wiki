# Recovery images

AXP.OS comes with a restricted and limited recovery which ensures no one can tamper with your device (as far as possible - as the bootloader cannot be locked on every device).

### AXP.OS recovery

The recommended way to install AXP.OS when you come from any OS including STOCK and no TWRP image exists.

That being said there is one **exception** to this rule: If there is a factory image available (e.g. any Google Pixel device) it is recommended to flash via _**fastboot**_ (see the installation guide for your device!).

- Official AXP.OS recovery builds:
   - [Samsung J5 2017](https://leech.binbash.rocks:8008/axp/j5y17lte/recovery/)
   - [OnePlus 7T](https://leech.binbash.rocks:8008/axp/hotdogb/recovery/)

- Planned (i.e. NOT yet released):
   - [LG G4 (any model)](https://leech.binbash.rocks:8008/axp/g4/recovery/)
   - [OnePlus 7T pro](https://leech.binbash.rocks:8008/axp/hotdog/recovery/)

### TWRP

Sometimes it is required to boot into a more advanced recovery and while not supported you can check my own TWRP builds or the latest official ones:

- Official builds: [TeamWin Website](https://twrp.me/Devices/) (older but well official)
    - Oneplus 7T [(hotdogb)](https://twrp.me/oneplus/oneplus7t.html)
    - Oneplus 7T pro [(hotdog)](https://twrp.me/oneplus/oneplus7tpro.html)
- My own: [TWRP builds](https://leech.binbash.rocks:8008/TWRP/) (often newer, more bugfixes but unofficial)
    - Oneplus 6T known issues + [source](https://github.com/AXP-OS/android_device_oneplus_fajita/blob/twrp-a12)
    - Oneplus 7T pro known issues + [source](https://github.com/AXP-OS/android_device_oneplus_hotdog/tree/twrp-a12)
    - Samsung J5 2017 known issues + [source](https://github.com/AXP-OS/device_samsung_j5y17lte/tree/android-10.0_twrp)
- Usage: `fastboot boot twrp.img`

**Note:**

_AXP.OS comes with its own recovery so if you **flash** a custom recovery it gets overwritten on next update! Even worse if you own a device which does not have a dedicated recovery partition (e.g. the OnePlus 6T) flashing TWRP will remove Magisk and needs to be manually re-flashed afterwards, so causing just trouble at the end._