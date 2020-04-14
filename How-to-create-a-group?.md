# Follow these steps:
**1)**	Go to TabList/config.yml and set `change-prefix-suffix-in-tablist` to true

**2)**	Now find option `use-vault-group-names` <br>
-  true **-** When setting TabList groups you'll have to set same group name as the permissions group. Vault plugin is required. <br>
- false **-** When setting TabList groups you'll have to specify a permission and then set it to the permissions group.

**3)**	Type `/tablist reload`

**4)**	Go to TabList/groups.yml and set groups.

Setting groups.yml
---
### How can I create a group?
If you have `use-vault-group-names: true` in config.yml, you must set same group name as permissions group's name. <br>
Instead of the group name you can also type here player's name.

### **Example**
```
groups:
  Default:
    prefix: "&7"
    suffix: ""
    permission: tablist.default (Only needed if you have use-vault-group-names: false)
  Admin:
    prefix: "%anim:Admin%"
    suffix: "&7 <62>"
    sort-priority: 1 (Optional if you want to sort the players)
  PlayerName:
    prefix: "&a[MyGroup] &7"
    suffix: ""
    sort-priority: 2
```

## The groups are not working?
- Make sure you have disabled the `use-vault-group-names` option in config file, **if you not** using Vault.
  - If you using the Vault, you don't need to disable this, because this option ignores the permission checking in that group, **so you need to specify the correct group name instead of permission in the section.**
- But still not work. Why? Make sure you have configured correctly the tablist group permission to that permission system group.
- Make sure you not have any scoreboard plugin installed on your server. If have one then you should remove or disable that, because in some softwares the tablist groups will break with that.
- Make sure you not given the world name where you are.
- Make sure you disabled the `tabname.enable` option in config.
- nop again, make sure you have disabled the `use-essentials-nickname` & `use-displayname` option in config file.
- no again, reload the plugin. hahhhhhh..

If it absolutely not works, then the last idea is to remove the `scoreboard.dat` file from your world folder and restarting your server.