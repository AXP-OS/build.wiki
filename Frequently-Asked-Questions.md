# Divest OS specific FAQ

AXP.OS is based on Divest OS and so you definitively should check out the FAQ and Known Issues of their homepage first before going any further:

- Known Issues: [here](https://divestos.org/pages/broken)
- FAQ: [here](https://divestos.org/pages/faq)

## eSIM management

While it is noted in the Divest OS FAQ, here a short notice how to enable this as well:

on supported devices you can enable the virtual SIM (eSIM / eUICC) support via `Android Settings -> Security -> "Enable eUICC management"`.

**After a reboot** you will find a new app named "OpenEUICC" and you can also use `Android settings -> Network&Internet -> SIMs` to add a new eSIM. _Note: You might need to enable "Dual SIM" in the OpenEUICC app first._

# AXP.OS specific FAQ

## What's inside?

See [Features](https://github.com/AXP-OS/build/wiki/Features)

## Debug logs

See [Grab-Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs)

## Magisk

- [Magisk: App not installed?!](https://github.com/sfX-android/android_vendor_extendrom/wiki/FAQ#magisk-app-not-installed)
- [Magisk: "Requires Additional Setup" on start](https://github.com/sfX-android/android_vendor_extendrom/wiki/FAQ#magisk-requires-additional-setup-on-start)
- [Banking/Hide root](https://github.com/AXP-OS/build/wiki/hide-root)

## no GCM available / Google Play service required

Ensure you have the following activated in microG settings:

- Google device registration
- Cloud Messaging
- Allow apps to find accounts (will fix Whatsapp and others apps cannot find the google account)

If you still get this message also check the next topic here: [Possible fixes for stubborn apps](https://github.com/AXP-OS/build/wiki/Possible-fixes-for-stubborn-apps) topic.

## will my Banking / strict app work with AXP.OS?

It depends. Many apps will check for a custom OS and/or root and so might fail to start. 

If that happens there are 2 options you can try to make them work, read about them [here](hide-root)

## can you recommend any apps?

yes/no but here are some great lists containing FOSS alternative apps:

- https://divestos.org/pages/recommended_apps
- https://github.com/tycrek/degoogle (discontinued since Aug 2024, but still a huge list)
- https://github.com/pluja/awesome-privacy

## Google Play services update?

If you using Google play it might want updating the Google play services. Please see here for details and changes: [Google System Updates](https://support.google.com/product-documentation/answer/14343500?hl=en)

## Is there a list where the source code is hosted?

1. **main** source code: https://code.binbash.rocks/AXP.OS
2. **mirror** of 1: https://codeberg.org/AXP-OS/
3. public **releases**: https://codeberg.org/AXP-OS_releases
4. public repos: https://code.binbash.rocks/AXP.OS-public
5. repos used for **reproducible builds**: https://github.com/AXP-OS