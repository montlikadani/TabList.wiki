## `Commands`
[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

; = writes more to one place

Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist (or /tl) | tablist.plugininfo | Main plugin info. | varied
/tl help | tablist.help | Help commands. | false
/tl reload (or rl) | tablist.reload | Reload the config files. | op
/tl disable | tablist.plugindisable | Disable the plugin. | op
/tl toggle | tablist.toggle | Toggle usage. | false
/tl toggle [on] | tablist.toggle.on | Toggle on the tab. | false
/tl toggle [off] | tablist.toggle.off | Toggle off the tab. | false
/tabname <name> | tablist.tabname | Change your or other player tab name. | false
/tabname [player] [name] | tablist.tabname.other | Change other tab name. | false
/tabname reset | tablist.reset | Reset you tab name. | false
/tabname reset [player] | Reset other tab name. | false
/tl get | tablist.get | Get player tab name. | false
/tl get [player] | tablist.get.other | Get other player tab name. | false

## `Other Permissions`
tablist.seetab - Allow to player to see the tab. - default: true

tablist.onlinestaff - Online staff permission for %onlinestaff% placeholder.

tablist.tabname.other - You can use "/tabname [player] <name>" command. - default: false

tablist.reset - You can use "/tabname reset" command. - default: false

tablist.reset.other - You can use "/tabname reset [player]" command. - default: false

tablist.cmd.tabcomplete - You can use [TAB] for commands. - default: false

tablist.get.other - Get other player tab name. - default: false