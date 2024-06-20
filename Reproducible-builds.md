
*) DivestOS patches kernel and android code which is "kind of" transparent. That means you can find _patch files_ ([^kernel_patches] + [^android_patches]) which will be applied by its _name/hash_ ([^scripts]) but you won't see the _resulting change **within** the kernel **code sources**_ anywhere.
This makes it **impossible** to create 1:1 reproducible builds as patches might or might not apply _differently_ on next run but not just that: investigating changes is not easily possible, too. For this you would need to check every single patch file (without the help of git). 

 In order to improve this AXP.OS:
 - forks any kernel used by AXP.OS
 - forks any LOS/AOSP source repo which gets patched
 - instead of using _git apply_ (as in DivestOS) AXP.OS uses _git am_ to keep the whole history of these patches with a fallback to use the `patch` command if needed

 All this has been implemented via the Ansible build [automation](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/axp/common/tasks) which is used to sync, build and patch any AXP.OS build.

 This approach allows to get full insights into _what_ has changed and _why_ but also making any AXP.OS build 100% _reproducible_ by using a specific **manifest**.
Whenever the patcher runs a new unique tag in the following format will be created: `YYYY-MM-DD_<device>_a<Android-version>`, e.g. `2024-05-15_j5y17lte_a10`. When selecting the tag on the kernel repo (e.g. [2024-05-15-dos.p444](https://github.com/AXP-OS/android_kernel_samsung_exynos7870/tree/2024-05-15-dos.p444)) you will see all changes up to this tag. 

 While AXP.OS uses the main branch during its OS builds you can easily identify the used tag by its date to review the changes or create a reproducible build.

 Last but not least you can also compare changes between patch tags now, e.g. https://github.com/AXP-OS/android_kernel_samsung_exynos7870/compare/2024-05-15-dos.p443..2024-05-24-dos.p456 .

 Note: as this is quite new and was a lot of work it might be not 100% finished at the time of writing and if you encounter any issues when creating a reproducible build let us know please!

[^scripts]: https://github.com/Divested-Mobile/DivestOS-Build/tree/master/Scripts/LineageOS-20.0/CVE_Patchers
[^kernel_patches]: https://gitlab.com/divested-mobile/kernel_patches
[^android_patches]: https://github.com/Divested-Mobile/DivestOS-Build/tree/master/Patches