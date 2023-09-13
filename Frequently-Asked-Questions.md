# Divest OS specific FAQ

AXP.OS is based on Divest OS and so you definitively should check out the FAQ and Known Issues of their homepage first before going any further:

- Known Issues: [here](https://divestos.org/pages/broken)
- FAQ: [here](https://divestos.org/pages/faq)

# AXP.OS specific FAQ

## Magisk App not installed?!

On a fresh install (i.e. not updating an existing release) the magisk app does not show up first. A reboot is required to make it available.

This is mainly bc the app itself can't be integrated as a system app anymore (magisk contains a stupid check for that) and must be installed in /data - which is not available in a ROM build.

also check: https://github.com/AXP-OS/issue-tracker/issues/2