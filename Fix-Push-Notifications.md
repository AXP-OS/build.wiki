## "Google Play Service is not installed"
## or
## your app's license check fails

Some apps are a bit stubborn when it comes to get push notifications and license checking. Known apps are: _Threema_, _Google Maps_ or _Tractive GPS_ (to name just some examples).

They are not (just) checking if there is the google play service installed but also check if the app is **linked** to the play store (i.e. exactly the package name: `com.android.vending`).

For these apps you likely get a warning/popup telling you that they cannot find google play services and/or they simply refuse to work or (in case of Threema) activating their own push notification service.

The solution is quite simple: the app HAS TO be linked with the play store (i.e. open app info -> "installed by ..." should list "Google Play Store" and not e.g. Aurora or F-Droid etc.

### Possible solutions

1. Uninstall the app and install it directly from the Google play store
2. Backup the app with [NeoBackup](https://f-droid.org/packages/com.machiav3lli.backup/), then in the NeoBackup settings set the _"package name of the installation program"_ to `com.android.vending`, then restore the previous backup'ed app

After that check the app info page again -> it should show "installed by Google Play Store".

If you use e.g. Aurora to keep your apps updated ensure you blacklist these apps there so they do not stop working after an update - or follow the above to restore them after.