If you've already created tablist groups in groups.yml as described [on this page](https://github.com/montlikadani/TabList/wiki/How-to-create-a-group), here you can find out how to set sort priority for those groups.

It's really simple!

Just add `sort-priority` to all groups as shown in this example:
```yml
groups:
  Default:
    prefix: "&7"
    tabname: "%player%"
    suffix: ""
    sort-priority: 1

  Admin:
    prefix: "%anim:Admin%"
    tabname: "%essentials_nickname%"
    suffix: "&7 <62>"
    sort-priority: 2

  PlayerName:
    prefix: "&a[MyGroup] &7"
    tabname: "%player%"
    suffix: ""
    sort-priority: 3
```

Higher priority = higher in the player list
