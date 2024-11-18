# System

* **CPU:** 40-core Intel Xeon Gold 5412U (-MCP-) **speed:** 2100 MHz
* **Mem:** 60 GB
* **Storage:** 3.45 TiB (~1 TiB on SSD)

# Location

- Germany (Frankfurt am Main)

# Setup

- Ubuntu 22.04 VM running on [Proxmox VE](https://www.proxmox.com/)
- no public access (access is granted via a VPN connection + SSH pubkey-only)

## Proxmox VE setup

- Full Disk Encryption via LUKS on all partitions
- Secure Boot enforced (LUKS unlock on boot is NOT handled using TPM! i.e. an unlock must happen manually for enhanced security)
- no public access (access is granted via a VPN connection + SSH pubkey-only)

# Build time averages

some examples (last updated: **2024-11-18**) for AXP.OS builds which are covering the following specs:

- clean builds (i.e. emptied `out/`)
- calculated only build time (i.e. w/o preparation like git reset/sync etc and w/o post-tasks like release, git push etc)
- using fast SSD storage for Android sources and `out/`

|Android version|Average build time|
|-|-|
|Android 9|~18-22 minutes|
|Android 10|~25-35 minutes|
|Android 11|~20-25 minutes|
|Android 12|N/A|
|Android 13|~35-45 minutes|
|Android 14|no current results. previously: ~60-80 minutes*|

(*) _old server setup with less cores, RAM and slower storage_