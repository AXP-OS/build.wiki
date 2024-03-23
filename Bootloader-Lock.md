# bootloader (re-)lock

Yes you read correctly: some devices can lock their bootloader again! Why is that so amazing? The most important thing: security. When your bootloader is locked no one can install or modify without you noticing it. 

Let's say you loose your phone and your bootloader is _unlocked_. The person can boot into fastboot and flash a custom recovery of his choice and have full access to your data (if not having a pin set) but also can tamper e.g. your system partitions like installing malware. Yea for that the attacker needs physical access to your phone but there is malware around and this is REAL which uses bugs to install themselves even on your system partition. For this the attacker does NOT need physical access to your phone.

On a _locked_ bootloader the device won't boot anymore as a modification like that will be detected immediately and avoid you getting hacked, credentials exposed and whatever the malware is doing.

Anyways.. yea one can say both attack variants are not _THAT_ critical or at least affecting you as you are paying attention on what you do but .. there is a always a risk of undetectable malware like the good old drive-by downloads etc. so .. its all up to you if you want to have that extra barrier or not.. also keep in mind that if your phone gets stolen or lost it is much easier to hijack it of course.

# Checklist: is bootloader lock for you?!

If you answer anyone - even just 1 - of the following with YES - then **KEEP AWAY FROM LOCKING your bootloader**!

1. I want to remove (not just disable) system apps
1. I want to add / convert apps into system apps (e.g. Titanium Backup offers such an option)
1. I want to update Magisk to the latest version
1. I want to change init scripts, XMLs or anything else within system/, product/ etc partitions
1. I want to use an ad-blocker which modifies the "hosts" file (system partition - using the magisk module works fine though!)
1. I want to install another recovery then the one coming with AXP.OS
1. I want to flash GApps (THIS WILL **NOT** WORK ANYWAYS! AXP.OS comes with microG included)
1. I want to flash anything else in recovery which modifies: boot, recovery, system or any other partition then userdata

Do you have answered at least 1 of the above with YES ? Then do **NOT** lock your bootloader. **It WILL brick your device if you try**.

if you can live with the above - **GO GO GO** :)

# Lock your bootloader!

## Downloads

First of all you need the AVB key for your device: [here](https://github.com/sfX-android/update_verifier)

## Backup!

backup all your data. I am serious -> EVERYTHING. Your userdata partition will be **FORMATTED** during the lock process and there is no way around. so use e.g. NeoBackup or any other you trust. It will not hurt also having a TWRP backup - just for the case..

## boot recovery

1. flash AXP.OS
1. reboot to the bootloader / fastboot
1. _note: if you ever flashed a **factory** image (pixel device) you can skip the following 2 steps_
   1. type: `fastboot erase avb_custom_key`
   1. type: `fastboot flash avb_custom_key <device>_AXP.OS_avb_pkmd.bin` (which is the file you downloaded earlier)
1. type: `fastboot oem lock`  or: `fastboot flashing lock`
1. approve locking the bootloader on the phone's screen
1. `< take a deeeeeeep breath >`
1. on some devices recovery will load and format userdata automatically
1. if not: choose factory reset -> format(!) data (there is no way around)
1. boot Android -> you will likely see a new bootloader message warning that you have a custom OS installed - but it will load
   1. if you see an ID string like "`ID: aabbcc112ddd...`" verify it against the one for the installation guide
1. congrats! you now running on a locked bootloader + AXP.OS
1. start the Magisk app (requires internet), accept the install request and open the magisk app afterwards and let it reboot when asked
1. enjoooooy :)

# Locked - now what?

## OEM unlock option

The above does not mention one additional step: _disabling OEM unlock in developer options_. For a reason. I mean you CAN uncheck that option now that all is running fine **but** you don't get any more security tbh.

The reason is if you keep it checked an attacker is able to unlock your device but it WILL format the encryption keys when done. that means no way to access your data anyways. If you want to avoid even that then feel free to uncheck OEM unlock in developer settings as well but then a brick will require low level recovery tools to bring your device back to life.

## Magisk

I recommend to disable _automatic update checking_ within magisk settings - remember: when flashing a newer version of magisk it WILL brick your device. you have to wait for me updating it within AXP.

Almost everything you do within Magisk can EASILY BRICK your device, e.g. installing a magisk module which tampers your system partition: **BRICK**. So really really check if a module touches anything mentioned in the above checklist topic.

You can use all standard root functions, magisk hide, zygisk, systemless-hosts-list, deny-lists and even re-pack the magisk app without a problem though.

## Bricked O_o

Always keep an eye on the above "Checklist" topic! If you change/do something mentioned there you will brick your device with a snap of a finger.

Android does not boot anymore because you flashed a newer version of Magisk or changed something within the protected partitions:

1. boot recovery
1. flash the current AXP.OS version (`adb sideload ...`) or a later release and reboot

recovery does not load bc you flashed another recovery:

1. wait for the next OTA and it will be fixed automatically
1. or unlock + flash AXP.OS + re-lock the bootloader again (this will FORMAT the userdata partition!)
