## `Commands`
[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist (or /tl) | tablist.plugininfo | Main plugin info. | varied
/tl help | tablist.help | Help commands. | false
/tl reload (or rl) | tablist.reload | Reload the config files. | op
/tl disable | tablist.plugindisable | Disable the plugin. | op
/tl toggle | tablist.toggle | Toggle usage. | false
/tl toggle [on] | tablist.toggle.on | Toggle on the tab. | false
/tl toggle [off] | tablist.toggle.off | Toggle off the tab. | false
/tabname <_name_> | tablist.tabname | Change your or other player tab name. | false
/tabname [player] [name] | tablist.tabname.other | Change other tab name. | false
/tabname reset | tablist.reset | Reset you tab name. | false
/tabname reset [player] | tablist.reset.other | Reset other tab name. | false
/tl get | tablist.get | Get player tab name. | false
/tl get [player] | tablist.get.other | Get other player tab name. | false

## `Other Permissions`
tablist.seetab - Allow to player to see the tab. - default: true

tablist.onlinestaff - Online staff permission for %onlinestaff% placeholder.

tablist.cmd.tabcomplete - You can use [TAB] for commands. - default: false