# Updating AXP.OS

All AXP.OS devices support OTA ([Over The Air](https://source.android.com/docs/core/ota)) updates so there is no need for manually downloading / flashing once you have AXP.OS running. In case of trouble you can also use the recovery to sideload an update though.

Here the major steps for updating your system:

1. always watch the [Changelog](https://github.com/AXP-OS/build/wiki/Changelog) page for important hints and news for your device
1. always watch the [automation channel](https://github.com/AXP-OS/build/wiki#for-users), too - major impacts will be announced here first
1. if you don't want to wait for the regular updater check, open `Android Settings -> Updater -> Press the circled arrow to check for updates`
1. **IMPORTANT**: before actually _installing_ (on non-A/B devices) or at latest before _rebooting_ (on A/B devices) you should **unhide** Magisk if it is currently hidden!*

> [!IMPORTANT]
> *) _If you don't it is possible that the system gets confused and the Magisk icon disappears after the update. If that happens:_
> - _try a reboot_
> - _if it still does not show up: ensure you remove any leftovers of the previously hidden Magisk (i.e open the App drawer and search for your previously chosen Magisk app name)_
> - _then install the [official Magisk apk](https://github.com/topjohnwu/Magisk/releases) and hide it again. When downloading Magisk it is recommended to use the latest version as written in the Changelog and **not** simply the latest one available!_
> 
> Do **not (i.e. NEVER EVER)** INSTALL Magisk via the "Install" button! Just the apk is enough. Anything else can lead into a non-booting system.


## Manual update

### Via Updater

1. pen `Android Settings -> Updater -> 3 dots menu

### Via ADB / recovery

- or via recovery (`adb sideload AXP.OS.zip` - taken from https://leech.binbash.rocks:8008/axp/ -> your device <- so **not** the `factory` one)
