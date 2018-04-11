## `Commands`
[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

; = writes more to one place

Command | Permission | Description
------------ | ------------- | ------------- 
/tablist (or /tl) | tablist.plugininfo
Content in the first column | Content in the second column | fg

- /tablist (or /tl) - Main plugin info.
- /tl help - Help commands.
- /tl reload (or rl) - Reload the config files.
- /tl disable - Disable the plugin.
- /tl toggle <on;off> - Toggle the tab.
- /tabname <[player];name>;[reset] <player;name> - Change your or other player tab name.
- /tl get [player] - Get player tab name.

## `Permissions`
tablist.reload - You can use the "/tl reload" command. - default: op

tablist.seetab - Allow to player to see the tab. - default: true

tablist.plugininfo - You can use the "/tl" command. - default: varied (You can edit it in the configuration.)

tablist.plugindisable - You can use the "/tl disable" command. - default: op

tablist.help - You can use "/tl help" command. - default: false

tablist.onlinestaff - Online staff permission for %onlinestaff% placeholder.

tablist.tabname - You can use "/tabname" command. - default: false

tablist.tabname.other - You can use "/tabname [player] <name>" command. - default: false

tablist.reset - You can use "/tabname reset" command. - default: false

tablist.reset.other - You can use "/tabname reset [player]" command. - default: false

tablist.toggle - You can use the "/tl toggle" command. - default: false

tablist.toggle.off - You can use the "/tl toggle off" command. - default: false

tablist.toggle.on - You can use the "/tl toggle on" command. - default: false

tablist.cmd.tabcomplete - You can use [TAB] for commands. - default: false

tablist.get - Get player tab name. - default: false

tablist.get.other - Get other player tab name. - default: false