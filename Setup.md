# First steps

## Exclude apps from updating

Some parts within AXP.OS are baked in and cannot / should not be touched at all. These are:

- **Google Play** (disabling is totally fine though, see next topic)
- **Google Play Services**
- **microG** (when your bootloader is [locked](https://github.com/AXP-OS/build/wiki/Bootloader-Lock))
- **Magisk** (when your bootloader is [locked](https://github.com/AXP-OS/build/wiki/Bootloader-Lock))

When using Aurora ensure that you set a deny-list for all these. While on it keep an eye on the [Push-Notifications](https://github.com/AXP-OS/build/wiki/Fix-Push-Notifications) topic as this is something you might run into as well when using some apps.

## Setup Google Play

Using Google play requires microG and signature spoofing support which is handled in the next topic "Activate Google support". 

If you do **not** want to use any google service simply disable the Google Play app and do not enable Signature spoofing support.

## Setup Magisk

1. see [First-time](https://github.com/AXP-OS/build/wiki/Frequently-Asked-Questions#magisk-app-not-installed) setup
1. and [additional-setup](https://github.com/AXP-OS/build/wiki/Frequently-Asked-Questions#magisk-requires-additional-setup-on-start) message

## Setup Aurora

Aurora comes with the corresponding Aurora Service:

1. In the app drawer choose Aurora Services
1. touch "Permissions"
1. grant access
1. open Aurora
1. set "Aurora Service" at the "Installer" page
1. follow the rest of the initial config wizard and grant permission as requested

# Optional: Activate Google support

AXP.OS comes with [microG](https://microg.org/) included, as well with the Google Play store (internal name "Phonesky") but **both are not activated by default** (this a wanted that way).

In order to *activate* these you need to follow some simple steps.

The very first step: 

## Global signature spoofing toggle

AXP.OS comes with an [extendrom feature](https://github.com/sfX-android/android_vendor_extendrom/wiki/Signature-spoofing-support) which requires to globally switch signature spoofing on first. 

If the required toggle is **not** enabled or **disabled later** signature spoofing will be denied - even when you have it allowed for an app before.

1. Enable [Developer Options](https://developer.android.com/studio/debug/dev-options#enable)
2. Enable signature spoofing for microG:

![ttps://github.com/sfX-android/android_vendor_extendrom/raw/main/wiki/sigspoof/](https://github.com/sfX-android/android_vendor_extendrom/raw/main/wiki/sigspoof/01-devoption-onoff.png)

From now on all apps which requests signature spoofing will PROMPT you and you can decide on a per-app base to allow or deny it.

This means the app must explicitly requests signature spoofing and you might need to do that step manually for apps which don't (like the Google Play store).

### microG 

microG simulates and implements the existence of the Google framework required to use e.g. the Google Maps API or receiving Push notifications. If you want to use the Google Play store and/or use apps which need to communicate with the Google API's you have to configure microG as follows:

1. Ensure signature spoofing is enabled in developer options (see above)
1. open the microG settings app -> Self-Check:
   - touch "System grants signature spoofing permission" -> you get a prompt to allow signature spoofing
   - scroll down and find any entry with a missing check mark and touch it to enable it. at the end all (except "Phonesky" entries) must have a checkmark
1. In order to make Push notifications work enable in the same microG settings app:
   - Google device registration
   - Cloud Messaging

Now you're set and Push notifications and all other supported microG features should work (take a look at "Troubleshooting" if not).

Some apps require you to be installed by the google play store to work properly but no worries: you can simply disable the play store as soon as you are finished (depends on the app, e.g. if the app checks a license you might need to keep it enabled)!

### Google Play store

AXP.OS comes with a patched Google Play store based on the great work of [Nanolx](https://gitlab.com/Nanolx/microg-phonesky-iap-support) but [greatly enhanced](https://github.com/AXP-OS/microg-phonesky-iap-support/) to support more recent Android versions, latest Play store release and more bug-free (i.e. no crashes).

1. Ensure signature spoofing is enabled in developer options (see above)
1. Ensure microG settings app has all checkboxes enabled - except "Phonesky" entries
1. Find the Google Play store in the app drawer, long press it and open the (i) - app info screen
1. open "Permissions" ->  "Spoof package signature" and switch from "Don't allow" to "Allow":

![https://github.com/sfX-android/android_vendor_extendrom/raw/main/wiki/sigspoof/](https://github.com/sfX-android/android_vendor_extendrom/raw/main/wiki/sigspoof/07-app-permission-manual-enablement.png)

5. Open the microG settings app again and verify all checkboxes are enabled - **including** "Phonesky" entries

From now on you can use the Google Play store as usual. You can disable/eanble it at any time later (if no app does any licence checks in the background to function properly).

## Follow DOS's best practices

As you should know AXP.OS is based on DivestOS and they include some very good post install steps mentioned

[here](https://divestos.org/pages/post_install)


## Troubleshooting

### no GCM available / Google Play service required

Ensure you have the following activated in microG settings:

- Google device registration
- Cloud Messaging

If you still get this message, ensure you install the app DIRECTLY from the google play store, not by Aurora (or similiar) or from restoring a backup! 

E.g. when you restore an app by a backup tool like Titanium Backup the app will not work properly. Instead install the app from the play store and start it once, close it and THEN restore the app data (not the apk) from your backup.

For more details and additional steps follow the [Fix-Push-Notification](https://github.com/AXP-OS/build/wiki/Fix-Push-Notifications) topic.
