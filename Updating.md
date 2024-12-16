# Updating AXP.OS

## Via the integrated Updater (recommended)

All AXP.OS devices support OTA ([Over The Air](https://source.android.com/docs/core/ota)) updates so there is no need for manually downloading / flashing once you have AXP.OS running. In case of trouble you can also use the recovery to sideload an update though.

_Updates via OTA or adb sideload will keep all your data and self-installed apps._

Here the major steps for updating your system:

1. always watch the [Changelog](https://github.com/AXP-OS/build/wiki/Changelog) page for important hints and news for your device
1. always watch the [automation channel](https://github.com/AXP-OS/build/wiki#for-users), too - major impacts will be announced here first
1. if you don't want to wait for the regular updater check, open `Android Settings -> Updater -> Press the circled arrow to check for updates`
1. **IMPORTANT**: before actually _installing_ (on non-A/B devices) or at latest before _rebooting_ (on A/B devices) you should **unhide** Magisk if it is currently hidden!*

The process of an OTA will validate the download before it offers to actually start an _installation_. 
That means you can install updates only if the downloaded zip is **not tampered** and only when it is signed by a **known and valid signature** (i.e. signed by an [AXP.OS key](https://github.com/sfX-android/update_verifier/) which must be also valid for this device).
If the signature is invalid or the file is corrupt you will see a warning in the Updater app, you cannot install the update and the downloaded file gets removed automatically.

> [!IMPORTANT]
> *) _If you don't it is possible that the system gets confused and the Magisk icon disappears after the update. If that happens:_
> - _try a reboot_
> - _if it still does not show up: ensure you remove any leftovers of the previously hidden Magisk (i.e open the App drawer and search for your previously chosen Magisk app name)_
> - _then install the [official Magisk apk](https://github.com/topjohnwu/Magisk/releases) and hide it again. When downloading Magisk it is recommended to use the latest version as written in the Changelog and **not** simply the latest one available!_
> 
> Do **not (i.e. NEVER EVER)** INSTALL Magisk via the "Install" button! Just the apk is enough. Anything else can lead into a non-booting system.


## Manual update

### Via Updater

_Note: during the local update process the zip validation happens identically as written above._

1. [download](https://axpos.org/dl.html) the latest release for your device (_for Pixels: choose "OS zip"_)
1. open `Android Settings -> Updater -> 3 dots menu -> Local update` and select the downloaded zip
1. follow the instructions and ensure you do not miss the hint above regarding Magisk

### Via ADB / recovery

_Note: as long as you use the recommended AXP.OS recovery and not a custom recovery it will also check for a valid signature and if the zip is tampered or not. This is one of the reasons why the AXP.OS recovery is highly recommended and should be used always._

1. [download](https://axpos.org/dl.html) the latest release for your device (_for Pixels: choose "OS zip"_)
1. reboot your device into recovery and select `Apply update -> Apply from ADB`
1. use `adb sideload AXP.OS.zip` to flash the update

### Via fastboot (last resort)

> [!WARNING]
> This method skips any validations and will fully overwrite an existing system without any further checks (other then obvious one like if the device is matching etc).
>
> It is highly recommended to check if the checksum hash is valid before flashing such a factory zip and compare it not just with the one from the download site but also from the [automation channel](https://github.com/AXP-OS/build/wiki#for-users).

If there is a factory zip for your device available you can use this one to flash it via fastboot like described in the Installation guide of your device **but beware**: 

:warning: you will loose all your apps and settings as it will factory reset. :warning: 

If there is a need for a flashable one without factory reset [let us know](https://github.com/AXP-OS/build/wiki#support).
