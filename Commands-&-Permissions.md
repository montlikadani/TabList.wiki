## `Commands`
[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

; = writes more to one place

- /tablist (or /tl) - Main plugin info.
- /tl help - Help commands.
- /tl reload (or rl) - Reload the config files.
- /tl disable - Disable the plugin.
- /tl toggle <on;off> - Toggle the tab.
- /nick [player] <nickname> - Changing your nickname or player nick name.
- /unnick [player;all] - It will change your nickname to its original name.
- /tl get [player] - Get player nick name.

## `Permissions`
tablist.reload - You can use the "/tl reload" command. - default: op

tablist.seetab - Allow to player to see the tab. - default: true

tablist.plugininfo - You can use the "/tl" command. - default: varied (You can edit it in the configuration.)

tablist.plugindisable - You can use the "/tl disable" command. - default: op

tablist.help - You can use "/tl help" command. - default: false

tablist.unnick - You can use "/unnick" command. - default: false

tablist.nick - You can use "/nick" command. - default: false

tablist.unnick.other - You can use "/unnick [player]" command. - default: false

tablist.toggle - You can use the "/tl toggle" command. - default: false

tablist.toggle.off - You can use the "/tl toggle off" command. - default: false

tablist.toggle.on - You can use the "/tl toggle on" command. - default: false

tablist.nick.other - You can use "/nick [player] <nickname>" command. - default: false

tablist.cmd.tabcomplete - You can use [TAB] for commands. - default: false

tablist.unnick.all - Unnick all players. - default: false

tablist.get - Get your nick name. - default: false

tablist.get.other - Get other player nick name. - default: false