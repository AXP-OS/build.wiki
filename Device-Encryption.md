# Encryption types

AXP.OS will force-encrypt every device automatically on first boot. If you are about to [port](https://github.com/AXP-OS/build/wiki/port-guide) a new device to AXP.OS you should always try to get the latest supported encryption method available for your hardware.

These are the encryption methods and their state:

* **Full Disk Encryption (FDE):** `not supported` (weither by AXP.OS nor Android)
* **File Based Encryption v1 (FBEv1):** `supported`, always check if you can upgrade to FBEv2 though
* **File Based Encryption v2 (FBEv2):** `supported`, if possible: get it!

references:

- [FBE encryption](https://source.android.com/docs/security/features/encryption/file-based)
- [FBE metadata encryption](https://source.android.com/docs/security/features/encryption/metadata)
- [FBE adoptable storage](https://source.android.com/docs/security/features/encryption/file-based#enabling-fbe-on-adoptable-storage)
- [legacy FDE encryption](https://source.android.com/docs/security/features/encryption/full-disk)

## Migrating from FDE

AXP.OS will **not** support FDE and so you have to move to FBE v1 or v2 first.

## Implementing FBEv1

### fstab

TBD

### kernel

TBD

## Implementing FBEv2

### fstab

reference commit: [hotdog](https://github.com/AXP-OS/android_device_oneplus_hotdog/commit/492ab254d4733358481ee19cc96a1241e005997b)

### kernel

#### general

~~~
CONFIG_CRYPTO_AES_ARM64_CE_BLK=y
CONFIG_CRYPTO_SHA2_ARM64_CE=y
~~~

If your device uses **UFS-based** storage:

~~~
CONFIG_SCSI_UFS_CRYPTO=y
~~~

OR if your device uses **eMMC-based** storage instead:

~~~
CONFIG_MMC_CRYPTO=y
~~~

If you will **not** be using inline encryption hardware set also:

~~~
CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK=y
~~~

#### v3.18 - v4.13

~~~
CONFIG_EXT4_ENCRYPTION=y
CONFIG_F2FS_FS_ENCRYPTION=y
~~~

For Metadata encryption

~~~
CONFIG_DM_CRYPT=y
~~~

#### v4.14 - v5.1

~~~
CONFIG_EXT4_ENCRYPTION=y
CONFIG_F2FS_FS_ENCRYPTION=y
CONFIG_BLK_INLINE_ENCRYPTION=y
CONFIG_FS_ENCRYPTION=y
CONFIG_FS_ENCRYPTION_INLINE_CRYPT=y
~~~

For Metadata encryption

~~~
CONFIG_DM_DEFAULT_KEY=y
#CONFIG_DM_CRYPT is not set
~~~

#### v5.1 or higher

~~~
#CONFIG_EXT4_ENCRYPTION is not set
#CONFIG_F2FS_FS_ENCRYPTION is not set
CONFIG_BLK_INLINE_ENCRYPTION=y
CONFIG_FS_ENCRYPTION=y
CONFIG_FS_ENCRYPTION_INLINE_CRYPT=y
~~~

For Metadata encryption

~~~
CONFIG_DM_DEFAULT_KEY=y
#CONFIG_DM_CRYPT is not set
~~~