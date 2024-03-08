# Divest OS specific FAQ

AXP.OS is based on Divest OS and so you definitively should check out the FAQ and Known Issues of their homepage first before going any further:

- Known Issues: [here](https://divestos.org/pages/broken)
- FAQ: [here](https://divestos.org/pages/faq)

# AXP.OS specific FAQ

## What's inside?

See [Features](https://github.com/AXP-OS/build/wiki/Features)

## Debug logs

See [Grab-Logs](https://github.com/AXP-OS/build/wiki/Grab-Logs)

## Magisk

- [Magisk: App not installed?!](https://github.com/sfX-android/android_vendor_extendrom/wiki/FAQ#magisk-app-not-installed)
- [Magisk: "Requires Additional Setup" on start](https://github.com/sfX-android/android_vendor_extendrom/wiki/FAQ#magisk-requires-additional-setup-on-start)
- [Banking/Hide root](TBD)

## no GCM available / Google Play service required

Ensure you have the following activated in microG settings:

- Google device registration
- Cloud Messaging
- Allow apps to find accounts (will fix Whatsapp and others apps cannot find the google account)

If you still get this message, ensure you install the app DIRECTLY from the **Google Play Store** and **not** by Aurora (or similiar) or from restoring a backup! This is crucial important as apps often checks for the installation source.

E.g. when you restore an app by a backup tool like Titanium Backup the app will not work properly. Instead install the app from the play store and start it once, close it and THEN restore the app data (not the apk) from your backup.

For more details and additional steps follow the [Fix-Push-Notification](https://github.com/AXP-OS/build/wiki/Fix-Push-Notifications) topic.
