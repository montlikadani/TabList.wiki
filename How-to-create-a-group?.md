# Follow these steps:
**1)**	Go to TabList/config.yml and set `change-prefix-suffix-in-tablist` to true

**2)**	Type `/tablist reload`

**3)**	Go to TabList/groups.yml and set groups.

Setting groups.yml
---
### How can I create a group?
Instead of the group name you can also type here player's name.

### **Example**
```
groups:
  Default:
    prefix: "&7"
    suffix: ""
    permission: tablist.default (Only needed if you not want to use group names)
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
- Make sure you have configured correctly the tablist group permission to that permission system group.
- Make sure you not have any scoreboard plugin installed on your server. If have one then you should remove or disable that, because in some softwares the tablist groups will break with that.
- Make sure you not given the world name where you are.
- Make sure you disabled the `tabname.enable` option in config.
- no again, reload the plugin. hahhhhhh..

If it absolutely not works, then the last idea is to remove the `scoreboard.dat` file from your world folder and restarting your server.