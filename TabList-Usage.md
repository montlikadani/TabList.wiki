# Bukkit

### How do I enable the tablist?
You need to enable the **`tablist.enable`** option to work. (default is true)

### How do I hide the tablist when the player is in afk?
Enable **`hide-tab-when-player-vanished`** to make this happen.

Example

     tablist:
       hide-tab-when-player-vanished: true

### How can I disable some of the worlds so that the tab does not appear there?
Find the **`disabled-worlds`** list and write the names of the worlds you want to disable.

Example

     tablist:
       disabled-worlds:
       - world
       - myWorld

### How do I disable some players from appearing on the tab?
Find the **`blacklisted-players`** list and type the player names you want to disable.

Example

     tablist:
       blacklisted-players:
       - playerName
       - someone

### Set tablist update interval
This tells you how many milliseconds (ticks) to update the tab. Ticks are set to use animation.

20 ticks = 1 second

Example

     tablist:
       interval: 4

### Header and footer set
Here you can customize what text to display in the game on the header and footer, even with animation.

If the header or footer is empty, then displays only one that has at least one letter or another.


Example

     tablist:
       header:
       - ""
       footer:
       - "&cThis is a footer."

**Per-world setting**

Find the **`per-world.enable`** option and enable to work.

Example

     tablist:
       per-world:
         lobby:
           header:
           - "&aThis is a per-world plugin."
           footer:
           - "&cThis is a footer."

**How do I create the "world" named tablist?**

Simply specify the "world" named world and specify header & footer lists, like the default.

Example

     tablist:
       per-world:
         lobby:
           header:
           - "&aThis is a per-world plugin."
           footer:
           - "&cThis is a footer."

*How do I create a per-world player tablist with named another player?**

Enter the name of the world that you want, and specify the player name.

Example

     tablist:
       per-world:
         lobby:
           per-player:
             header:
             - "&aThis is a per-world player plugin."
             footer:
             - "&cThis is a footer."
             - "&8Your name:&c %player_name%"

*How do I create a per-world group tablist with named a group?**

Enter the name of the world that you want, and specify the group name.

Example

     tablist:
       per-world:
         lobby:
           per-group:
             header:
             - "&aThis is a per-world group plugin."
             footer:
             - "&cThis is a footer."
             - "&8Rank: &e%vault_rank%"

**How do I create a per-player tablist with named me?**

Enter your own name and specify the header and footer list.

Example

     tablist:
       per-player:
         myName:
           header:
           - "&aThis is my &lTablist!"
           footer:
           - "&eThis is a footer with my format!"

**How do I create a per-group tablist with named my custom group?**

Enter the name of the group and specify the header and footer list.

**It is important that you enter the correct group name and the Vault handles it.**

Example

     tablist:
       per-group:
         Admin:
           header:
           - "&aThis is the&c Admin&b tablist!"
           - "&bGroup:&8 %vault_rank%"
           footer:
           - ""