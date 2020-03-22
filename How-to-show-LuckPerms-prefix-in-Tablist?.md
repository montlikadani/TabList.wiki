### **This is only for users who have LuckPerms and have already set the groups prefixes there.**

# Follow these steps:
**1)**	Install PlaceholderAPI plugin and run command `/papi ecloud download LuckPerms` and `/papi reload`

**2)**	Go to TabList/config.yml and set `change-prefix-suffix-in-tablist` to true and `placeholderapi` to true

**3)**	Make sure that  the `use-vault-group-names` option is set to true
        (or you can set it to false, but then you have to also set "permission:" for every group in groups.yml and then give this permission to a LuckPerms group)

**4)**	Type `/tablist reload`

**5)**	Go to TabList/groups.yml and set groups.


As prefix use placeholder **%luckperms_prefix%**. If you want you can also use this one for sufix **%luckperms_suffix%**.


## For example
If you have group named admin in LuckPerms, in TabList/groups.yml create group with the same name and set the LuckPerms prefix placeholder. Instead of group name you can also use the player name.

```
  admin:
    prefix: "%luckperms_prefix%"
    sufix: ""
    sort-priority: 1

  PlayerName:
    prefix: "%luckperms_prefix%"
    sufix: "%luckperms_suffix%"
    sort-priority: 2
```

## It doesn’t show the correct prefix?
1)	Check that you’ve used the same name for LuckPerms and TabList group
2)	Check that you’ve set the LuckPerms prefix correctly - https://github.com/lucko/LuckPerms/wiki/Prefixes,-Suffixes-&-Meta
3)	Check that in TabList/config.yml the option `use-displayname` is set to false
4)	Restart your server
