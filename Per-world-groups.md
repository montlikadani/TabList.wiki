**With LuckPerms permission context you can set different groups for a player, depending on the world the player's just in. How?**

### Step 1)
In TabList's groups.yml file create multiple groups like this, in each one change what you want (prefix, suffix) and the permission, which will define what world this will be displayed in. We'll create a 3 different per world groups `Developer` in this example.
```yml
groups:
  developer-world:
    prefix: '&aDEVELOPER '
    tabname: ''
    suffix: ''
    permission: tablist.g.developer-world
  developer-nether:
    prefix: '&cDEVELOPER '
    tabname: ''
    suffix: ''
    permission: tablist.g.developer-nether
  developer-end:
    prefix: '&dDEVELOPER '
    tabname: ''
    suffix: ''
    permission: tablist.g.developer-end
```

### Step 2)
Then in LuckPerms `Developer` group add those permissions like this, with the context of whatever world name you want.

![](https://i.imgur.com/gl7ucI6.png)

### Optional step
In case the player in this group is operator, just add this with value `false`, so the player doesn't get a random group assigned.

![](https://i.imgur.com/I5xyoe5.png)

**Now the prefix for players in Developer group will change depending on what world they're in!**