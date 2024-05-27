# About

AXP.OS will update the Play Store during its regular OS builds but if you do not want to wait you can update the play store manually as well.

## download & install prebuilts
 
- browse to the [Release page](https://github.com/AXP-OS/packages_apps_phonesky/releases)
- expand "Assets" at the release you want to install
- download the latest "Phonesky_AXP-OS-**signed**.apk"
- install it via e.g. `adb install Phonesky_AXP-OS-signed.apk`
- verify the version via `App info`

note: you can install only the `-signed` variants as these are signed with the AXP.OS key. any other Play Store (e.g. downloaded elsewhere) will be rejected and not installed.

## _building_ Play Store

This is for OS builders/developers only and shows the simple process of providing a new Google Play Store release which is compatible (i.e patched) with microG.

### Requirements

See https://github.com/AXP-OS/microg-phonesky-iap-support/blob/axp/README.md

### Process

1. grab the patcher repo: `git clone https://github.com/AXP-OS/microg-phonesky-iap-support phonesky`
1. Get the latest Google Play Store release from a trustworthy source. Ensure it is:
    - `Android 5+` and
    - `universal`
1. You HAVE TO scan it by [virustotal.com](https://www.virustotal.com/) regardless where you fetched it from.
1. save that APK in the same folder where you cloned the patcher repo from step 1
1. start the patcher: `APKTOOL_FLAGS=" --use-aapt2" ./patch-playstore <apk-name>`
1. Check the output, if all went fine test the APK:
    - login to google
    - tap through settings
    - check if you can update an app
    - check if you can install an app
1. If all checks went fine upload the created `_zipaligned` APK as a new release to https://github.com/AXP-OS/microg-phonesky-iap-support/releases
    - add the virustotal result link from step 3 to the release page
    - scan the patched Phonesky APK with [virustotal.com](https://www.virustotal.com/) and add that result link to the release page, too
    - add and commit the patch diff to the microg-phonesky-iap-support repo 
1. Add the release version in [extendrom](https://github.com/sfX-android/android_vendor_extendrom/blob/main/repo/packages.txt) 

### Troubleshooting

#### Out of Memory

If you get an error like `"Exception in thread "main" java.lang.OutOfMemoryError: Java heap space"` you have to adjust `/usr/bin/apktool`:

`javaOpts="-Xmx6g"`

#### APK does not build

Start the patcher in DEBUG mode like this: `DEBUG=yes APKTOOL_FLAGS=" --use-aapt2" ./patch-playstore <apk-name>`