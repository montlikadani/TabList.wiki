Setting
---
Full configuration: https://github.com/montlikadani/TabList/blob/master/groups.yml

To generate a new file for you, you need to **enable** the `change-prefix-suffix-in-tablist.enable` option in config.yml file.

> **(Optional)** - NOT needed

### How can I create a group?
You can create groups without limit, any group name are accepted.

**Example**
```
groups:
  mod:
    prefix: ""
    suffix: ""
    permission: ""
  '2':
    prefix: ""
  ......
```
The next is that if you do not want a prefix or suffix format, simply set it as follows:
```
  mod:
    prefix: ""
    suffix: ""
```

**(Optional)**
The next thing is that the player gets the group format from permission. This is the permission setting to the player gets that group if have permission.
```
  mod:
    prefix: ""
    suffix: ""
    permission: groups.mod
  '2':
    prefix: ""
    suffix: ""
    permission: groups.admin
```
Also, if you don't want to use the permissions, if you have Vault you should enable the `use-vault-group-names` option in configuration. It is important to specify the **correct** group name, which is in your permission system (eg. LuckPerms). (By default this enabled.)

**(Optional) Is it possible for group to be show only for the operator (op) players?**
Yes, with the **bypass-operator** option will helps.

Example:
```
  Owner:
    prefix: ""
    suffix: ""
    bypass-operator: false # ops will get this group if false
```

**(Optional)**
You can sort the groups in tablist, with setting the sort-priority interval. The sorting number starts with 0 or 1.

Example:
```
  Owner:
    prefix: "&b[&3Owner]&c "
    suffix: ""
    sort-priority: 0
```

Other
---
### Player groups
       players:
         examplename:
           prefix: "&a<2>&6"
           suffix: "&a<2>"
           sort-priority: 1 (sort priority on player list)

## Why the groups not work?
- Make sure you have disabled the `use-vault-group-names` option in config file, **if you not** using Vault.
  - If you using the Vault, you don't need to disable this, because this option ignores the permission checking in that group, **so you need to specify the correct group name instead of permission in the section.**
- Make sure you not using any scoreboard plugin, if using then write the `changing-type` to `namer` to work the groups.
- But still not work. Why? Make sure you have configured correctly the tablist group permission to that permission system group.
- Make sure you not given the world name where you are.
- Make sure you disabled the `tabname.enable` option in config.
- Still not. Make sure you have operator (/op) of your server, if you're the op then you should disable the `bypass-permission` to `false` in your group and set it to true in other groups.
- nop again, make sure you have disabled the `use-essentials-nickname` option in config file.
- no again, reload the plugin. hahhhhhh..