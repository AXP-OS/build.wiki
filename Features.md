# Current list of AXP.OS features

## General

* based on divestOS and graphene's hardened malloc
* OTA updates
* always current [ASB patches](https://source.android.com/docs/security/bulletin) (backported where necessary)
* hardened and focussing on [security and privacy](https://divestos.org/pages/technical_details#changes)
* SELinux enforced
* Encryption enforced
* Signed (by AXP.OS keys)
* pre-rooted by [EXTENDROM_PREROOT_BOOT](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_PREROOT_BOOT)
* signature spoofing support by [EXTENDROM_SIGNATURE_SPOOFING](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_SIGNATURE_SPOOFING)
* including several apps & configurations ([extendrom_package_list](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/defaults/main.yml#L28)) by [EXTENDROM_PACKAGES](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_PACKAGES)
* increased [key size + hash](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/defaults/main.yml#L65-L66) for signing keys wherever possible
* boot debug log added ([EXTENDROM_BOOT_DEBUG](https://github.com/sfX-android/android_vendor_extendrom/wiki/EXTENDROM_BOOT_DEBUG))
* increased usability by [device specific](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/templates) hand-picked adjustments
* [microG](https://microg.org/) included (signature spoofing must be explicitly enabled)
* current(!) and microG compatible [Google Play Store](https://github.com/AXP-OS/microg-phonesky-iap-support/releases) included (signature spoofing must be explicitly enabled)
* WireGuard VPN [Kernel module](https://www.wireguard.com/compilation)
* basic support for [Widevine DRM](https://developers.google.com/widevine/drm/overview) (i.e. no SafetyNet support)
* [eSIM](https://github.com/AXP-OS/packages_apps_OpenEUICC) support (A10 and later) for devices supporting euicc
* supporting a FULL(!) app & settings [backup & restore](https://github.com/AXP-OS/build/wiki/Backup-and-Restore)
* locking the bootloader on supported devices
* Home replacement of Trebuchet by [Neo Launcher](https://github.com/NeoApplications/Neo-Launcher)