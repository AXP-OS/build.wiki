# About

AXP.OS is build the classical way, no docker, no other container based performance killers.

## Requirements

- Ansible 2.9 or later - see [here](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
- Semaphore UI (it will work without but this is not covered here) - see [here](https://docs.ansible-semaphore.com/administration-guide/installation)
- System requirements are equal to divestOS: [here](https://divestos.org/pages/build#intro)

Ansible + Semaphore must un on the same machine while your build system can be independent so a complete different system.

Note: This guide does not cover the configuration of Ansible nor Semaphore. Use their corresponding documentation page to do so.

## Setup Semaphore

1. create a new project
1. **Key Store**:
   - name: `NoKey`
   - Type: `None`
1. **Repositories**:
   - name: `sfX-automation`
   - URL: `https://github.com/sfX-android/automation_scripts.git`
   - branch: `ansible`
   - Access Key: `NoKey`
1. **Environment**:
   - name: `AXP-<model>-<Android-Version>`
   - Extra Variables, depending on what you want to build: 
```
{
  "ROM_FLAVOR": "axp",
  "target_model": "hotdog",
  "android_shortversion": "a13",
  "git_repo_main_branch": "lineage-20.0",
  "post_cleanup": "true",
  "clean_basic": "true",
  "clean_out": "true",
  "reset_git": "true",
  "sign_build": "true",
  "release_build": "true",
  "nolog_gitreset": "true",
  "axp_allow_permissive": false
}
```
5. **Inventory**
   - name: `default`
   - type: `Static YAML` <br/>
     use `localhost` here if you build on the same machine where Ansbile + Semaphore are running.
     otherwise Ansible will try to connect to this machine to actually start building. 
     So if you use a different system ensure you can reach that one from your Automation server.
     
     This is how it should look like when using the same system as build server where Ansible+Semaphore are running:
```
---
# never use TABs here!!!!!

buildserver:
  hosts:
     localhost:

all:
  vars:
    CCACHE_DIR: "/home/ccache/somedir"
    BUILDHOME: /home/mybuilddir
    <etc ..>

```
6. **Task Templates**:
   - name: `AXP - A13 - hotdog`
   - Playbook Filename: `plays/build.yml`
   - Inventory: `default`
   - Repository: `sfX-automation`
   - Environment: `AXP-<model>-<Android-Version>`

Optional:

Define Survey Variables to interactively change parts of the build process:

#### Task Template - Survey Variables

Dirty or clean build (overrides `clean_out` from your `Environment`)
- name: `override_clean_out`
- Title: `Clean build?`
- Description: `true | false`


## Build instructions

1. **Task Templates**
1. Click **Build**

## Debugging

### Ansible

check your Ansible log (https://github.com/sfX-android/automation_scripts/blob/ansible/ansible.cfg -> `log_path`)

### Build

Every build once started(!) will generate a build log on the `[buildserver]` (see your _inventory_) in the home directory of the user in the format:

`~/build_<model>_a<androidversionnumber>_axp.log`

Example: `~/build_hotdog_a13_axp.log`