# About

Since the hard "over and out" cut ([source](https://divestos.org/pages/news#end)) of Divest OS it was unclear if and how AXP.OS will continue.

State: `2025-01-08`

## Tasks

Main challenges which need to be solved (not ordered):

- [ ] automating CVE kernel patcher
- [x] automating the ASB patching process
- [ ] Hypatia (more a personal thing)
    - [x] creating a forked hypatia app
    - [ ] automating signature db updates
    - [ ] F-Droid release
- [ ] Webview replacement / automating Mulch patching
    - [ ] F-Droid release (undecided if)
- [ ] Creating a `SLIM` variant for Divest OS users (see [#35](https://code.binbash.rocks:8443/AXP.OS-public/issue-tracker/issues/35))
- [ ] Moving all main repos to our self-hosted Gitea instance
- [ ] Setting up automated mirroring to Codeberg for all relevant repos (i.e. without those staying at github)
- unfortunately I cannot reach the Divest OS dev since the official statement which would make several tasks way easier..

## Progress details

The **kernel patching** is essential for an ongoing enhanced security. This part has been checked quickly and it seems to be solvable. Automation is the key though 
and it already has been [started to work](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/cve) on that topic. From what is known currently it *should* be possible to achieve continuing this part and even automate all or whole parts at least. As the process has just been started with it is unclear what challenges are behind the next corner though.

The **ASB patching** process has been adapted and [implemented](https://github.com/sfX-android/automation_scripts/blob/ansible/roles/axp/common/tasks/main.yml#L38-L41) via Ansible.

**Hypatia** has been [forked](https://github.com/AXP-OS/packages_apps_hypatia) already, a server has been setup, ci/cd building of the apk works and half of the dozens of signature sources have been [automated](https://github.com/sfX-android/automation_scripts/tree/ansible/roles/hypatiadb) to fetch and convert for hypatia. Atm it is unclear how the project will be named and when it will been released officially though. In any case it is planned to make it available via F-Droid.

**Webview** will be continued and work on that also has been [started](https://code.binbash.rocks:8443/AXP.OS/webview_mulch).

The (so-called) **SLIM** variant was requested by several users which should not contain root or Google Play and provide a Divest-like experience. The issue tracker has been updated to ask users which variant the request is made for (defaults to regular build). So if you came here as a Divest user and want such build feel free to [open a FR](https://code.binbash.rocks:8443/AXP.OS-public/issue-tracker/issues/new?template=.github%2fISSUE_TEMPLATE%2fsupport-new-device-request.yaml) and select the SLIM flavor there.