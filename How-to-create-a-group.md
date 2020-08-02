# Follow these steps:
**1)**	Go to TabList/config.yml and set `change-prefix-suffix-in-tablist` to true

**2)**	Type `/tablist reload`

**3)**	Go to TabList/groups.yml and set groups. Or use commands to setup some prefix/suffix for your group.

Using commands to setup group
---
### setprefix
There is an ability to make a group within this command. If you use `/tl setprefix <player/group> <prefix>`, then it will set the prefix for the given player and also it saves the given group name to the file.
### setsuffix
_same as above_
### setpriority
Using setpriority will adds ability to sort players in tablist. If you use `/tl setpriority <player/group> <priorityNumber>`, it will set the priority for the given player and also saves the group priority to the groups file. 

Setting groups.yml manually
---
Instead of the group name you can also type here player's name.

### **Example**
```
groups:
  Default:
    prefix: "&7"
    suffix: ""
    permission: tablist.default (Only needed if you don't use your permission plugin group names)
  Admin:
    prefix: "%anim:Admin%"
    suffix: "&7 <62>"
    sort-priority: 1 (Optional if you want to sort the players)
  PlayerName:
    prefix: "&a[MyGroup] &7"
    suffix: ""
    sort-priority: 2
```

### If you are looking for luckperms or any other permissions plugin prefixes
You can use PlaceholderAPI placeholders, install your permission plugin expansion (if required), and after you can use that group plugin placeholders, like we have luckperms and we using `%luckperms_prefix%`

## The groups are not working?
- Make sure you have configured correctly the tablist group permission to that permission system group if you have.
- Make sure you not have any scoreboard plugin installed on your server. If have one then you should enable the `use-own-scoreboard` option in config file.
- Make sure you not given the world name where you are.
- no again, reload the plugin.

If it absolutely not works, then the last idea is to remove the `scoreboard.dat` file from your world folder and restarting your server.