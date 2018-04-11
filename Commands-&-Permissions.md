## `Commands`
[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

; = writes more to one place

Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist (or /tl) | tablist.plugininfo | Main plugin info. | default: varied
/tl help | tablist.help | Help commands. | default: false
/tl reload (or rl) | tablist.reload | Reload the config files. | default: op
/tl disable | tablist.plugindisable | Disable the plugin. | default: op
/tl toggle <on;off> | tablist.toggle | Toggle the tab. | default: false
/tabname <[player];name>;[reset] <player;name> | tablist.tabname | Change your or other player tab name. | default: false
/tl get [player] | tablist.get | Get player tab name. | default: false

## `Other Permissions`
tablist.seetab - Allow to player to see the tab. - default: true

tablist.onlinestaff - Online staff permission for %onlinestaff% placeholder.

tablist.tabname.other - You can use "/tabname [player] <name>" command. - default: false

tablist.reset - You can use "/tabname reset" command. - default: false

tablist.reset.other - You can use "/tabname reset [player]" command. - default: false

tablist.toggle.off - You can use the "/tl toggle off" command. - default: false

tablist.toggle.on - You can use the "/tl toggle on" command. - default: false

tablist.cmd.tabcomplete - You can use [TAB] for commands. - default: false

tablist.get.other - Get other player tab name. - default: false