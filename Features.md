# Current list of AXP.OS features

## Note

_Up to `Dec 2024` AXP.OS was based on [Divest OS](https://divestos.org/index.html), see the EOL notice for Divest and its impact on AXP.OS [here](Divest_EOL)._

Due to this AXP.OS started in 2025 offering different [flavors](AOS‐Flavors).<br/>
The "Regular" one is still the main flavor and so default on new devices but users can request a "Slim" variant which gives a "Divest-like" experience.

## General

### Regular builds

* Using Graphene's hardened malloc
* OTA updates
* always current [ASB patches](https://source.android.com/docs/security/bulletin) (backported where necessary)
* hardened and focussing on [security and privacy](https://divestos.org/pages/technical_details#changes)
* SELinux enforced
* Encryption enforced
* Signed (by [AXP.OS keys](https://github.com/sfX-android/update_verifier))
* pre-rooted (Magisk) by [EXTENDROM_PREROOT_BOOT](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_PREROOT_BOOT)
* signature spoofing support by [EXTENDROM_SIGNATURE_SPOOFING](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_SIGNATURE_SPOOFING)
* including several apps & configurations ([extendrom_package_list](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/defaults/main.yml#L55)) by [EXTENDROM_PACKAGES](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_PACKAGES)
* increased [key size + hash](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/defaults/main.yml#L65-L66) for signing keys wherever possible
* boot debug log added ([EXTENDROM_BOOT_DEBUG](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_BOOT_DEBUG))
* increased usability by [device specific](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/templates) hand-picked adjustments
* [microG](https://microg.org/) included (signature spoofing must be explicitly enabled)
* more current(!) and microG compatible [Google Play Store](https://github.com/AXP-OS/microg-phonesky-iap-support/releases) included (signature spoofing must be explicitly enabled)
* WireGuard VPN [Kernel module](https://www.wireguard.com/compilation)
* basic support for [Widevine DRM](https://developers.google.com/widevine/drm/overview) (i.e. no SafetyNet support)
* [eSIM](https://github.com/AXP-OS/packages_apps_OpenEUICC) support (A10 and later) for devices supporting euicc
* supporting a FULL(!) app & settings [backup & restore](https://github.com/AXP-OS/build/wiki/Backup-and-Restore)
* locking the bootloader on supported devices
* Home replacement of Trebuchet by [Neo Launcher](https://github.com/NeoApplications/Neo-Launcher)
* extended list of F-Droid repositories ([1](https://github.com/sfX-android/android_vendor_extendrom/blob/main/fdroid_repos/molly.xml),[2](https://github.com/sfX-android/android_vendor_extendrom/blob/main/fdroid_repos/nailyk.xml),[3](https://github.com/sfX-android/android_vendor_extendrom/blob/main/fdroid_repos/threema.xml),[4](https://github.com/sfX-android/android_vendor_extendrom/blob/main/fdroid_repos/futo_org.xml))
* [AuroraStore](https://f-droid.org/de/packages/com.aurora.store/) included
* reproducible builds - see the [details](https://github.com/AXP-OS/build/wiki/Reproducible-builds)

### Slim builds

- coming soon