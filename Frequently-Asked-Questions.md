# Divest OS specific FAQ

AXP.OS is based on Divest OS and so you definitively should check out the FAQ and Known Issues of their homepage first before going any further:

- Known Issues: [here](https://divestos.org/pages/broken)
- FAQ: [here](https://divestos.org/pages/faq)

# AXP.OS specific FAQ

## Magisk App not installed?!

On a fresh install (i.e. not updating an existing release) the magisk app does not show up first. A reboot is required to make it available.

This is expected (and wanted) behavior. See _"[After I hidden the Magisk app, the app icon is broken](https://topjohnwu.github.io/Magisk/faq.html#q-after-i-hidden-the-magisk-app-the-app-icon-is-broken)"_ for details (it applies to this situation as well).

There was a workaround possible before but the app itself can't be integrated as a system app anymore (magisk contains a stupid check for that) and HAS TO be installed in /data - which is not available during the ROM build.

also check: https://github.com/AXP-OS/issue-tracker/issues/2