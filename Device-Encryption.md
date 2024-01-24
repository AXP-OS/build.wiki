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

AXP.OS will not support FDE and so you have to move to FBE v1 or v2 first.

## Implementing FBEv1

### fstab

TBD

### kernel

TBD

## Implementing FBEv2

### fstab

reference commit: [hotdog](https://github.com/AXP-OS/android_device_oneplus_hotdog/commit/492ab254d4733358481ee19cc96a1241e005997b)

### kernel

1. ensure you remove `CONFIG_DM_CRYPT=y` from your kernel config