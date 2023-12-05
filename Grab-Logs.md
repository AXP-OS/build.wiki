## Boot logs

First of all: not every device shares the same path where the boot logs get stored. This is due to different partitioning and so depends on the device.
 
Check the value of `[DEVICE-BOOT-DEBUG-PATH]` in the "Debugging" topic of the [Installation guide](https://github.com/AXP-OS/build/wiki#installation-guides) for your device.

#### if you can boot

1. boot Android
1. ensure you have USB debugging enabled in developer options
1. open a terminal on your PC and execute (obviously replace `[DEVICE-BOOT-DEBUG-PATH]` with the real value):
~~~
adb shell
su     (Magisk prompt should appear which you need to accept)
tar cvfz /sdcard/Download/logs.tgz /[DEVICE-BOOT-DEBUG-PATH]/boot_debug
exit
adb pull /sdcard/Download/logs.tgz
~~~
4. share the file `logs.tgz` you pulled by attaching it to a [new issue](https://github.com/AXP-OS/issue-tracker/issues) or to a related XDA post

#### if you can't boot

1. if you encounter a bootloop instead: you need to install TWRP first
1. once in TWRP ensure that "`[DEVICE-BOOT-DEBUG-PATH]`" is mounted in the "Mount" menu (if not mount it by ticking the box)
1. open a terminal on your PC and type (obviously replace `[DEVICE-BOOT-DEBUG-PATH]` with the real value):
~~~
adb pull /[DEVICE-BOOT-DEBUG-PATH]/boot_debug/crash.txt   (don't worry if that one fails it might not exists)
adb pull /[DEVICE-BOOT-DEBUG-PATH]/boot_debug/full.txt
adb pull /[DEVICE-BOOT-DEBUG-PATH]/boot_debug/full.txt.1   (don't worry if that one fails it might not exists)
adb pull /[DEVICE-BOOT-DEBUG-PATH]/boot_debug/kernel.txt   (don't worry if that one fails it might not exists)   
adb pull /[DEVICE-BOOT-DEBUG-PATH]/boot_debug/selinux.txt   (don't worry if that one fails it might not exists)
~~~~
4. share the log(s) you pulled by a paste service or create /attach it to [an issue](https://github.com/AXP-OS/issue-tracker/issues)

## Application / System logs

If an application of a functionality is not working as expected check and follow [this](https://xdaforums.com/t/guide-providing-a-good-logcat.3814517/) ("_specific issue_")