[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

### `Bukkit`
Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist (or /tl) | tablist.plugininfo | Main plugin info. | varied
/tl help | tablist.help | Help commands. | false
/tl reload (or rl) | tablist.reload | Reload the plugin. | op
/tl disable | tablist.plugindisable | Disable the plugin. | op
/tl toggle | tablist.toggle | Toggle usage. | false
/tl toggle [on] | tablist.toggle.on | Toggle on the tab. | false
/tl toggle [off] | tablist.toggle.off | Toggle off the tab. | false
/tabname <_name_> | tablist.tabname | Change your tab name. | false
/tabname [player] [name] | tablist.tabname.other | Change other tab name. | false
/tabname reset | tablist.reset | Reset your tab name. | false
/tabname reset [player] | tablist.reset.other | Reset other tab name. | false
/tl get | tablist.get | Get player tab name. | false
/tl get [player] | tablist.get.other | Get other player tab name. | false
/tl fakeplayers (or fp) | tablist.fakeplayers | Fake player command usage. | false
/tl fp add <_name_> | tablist.fakeplayers.add | Add a fake player. | false
/tl fp remove <_name_> | tablist.fakeplayers.remove | Remove a fake player. | false
### `BungeeCord`
Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist | tablist.help | Help commands. | false
/tablist reload (or rl) | tablist.reload | Reload the plugin. | false
/tablist disable | tablist.disable | Disable the plugin. | false

## `Other Permissions`
### Bukkit
tablist.* - Allow all TabList permission.

tablist.onlinestaff - Online staff permission for %staff-online% placeholder.

tablist.cmd.tabcomplete - You can use [TAB] for commands. - default: false
### `BungeeCord`
none