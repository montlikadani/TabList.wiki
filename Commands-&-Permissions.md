[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

### `Bukkit`
Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist (or /tl) | tablist.plugininfo | Main plugin info. | false
/tl help | tablist.help | Help commands. | false
/tl reload (or rl) | tablist.reload | Reload the plugin. | op
/tl disable | tablist.disable | Disable the plugin. | op
/tl toggle | tablist.toggle | Toggle on/off the tab. | false
/tabname (or /tname) <_name_> | tablist.tabname | Change your tab name. | false
/tname [player] [name] | tablist.tabname.other | Change other tab name. | false
/tname reset | tablist.reset | Reset your tab name. | false
/tname reset [player] | tablist.reset.other | Reset other tab name. | false
/tl get | tablist.get | Get your tab name. | false
/tl get [player] | tablist.get.other | Get other player tab name. | false
/tl fakeplayers (or fp) | tablist.fakeplayers | Fake player command usage. | false
/tl fp add <_name_> | tablist.fakeplayers.add | Add a fake player. | false
/tl fp remove <_name_> | tablist.fakeplayers.remove | Remove a fake player. | false
/tl fp list | tablist.fakeplayers.list | Lists all fake players. | false
/tl hideme | tablist.hideme | Hide yourself from other players. | false
/tl setprefix <_player_> <_prefix_> | tablist.setprefix | Sets the specified player prefix. | false
/tl setsuffix <_player_> <_suffix_> | tablist.setsuffix | Sets the specified player suffix. | false
/tl setpriority <_player_> <_priority_> | tablist.setpriority | Sets the specified player sorting priority. | false
/tl removeplayer <_player_> | tablist.removeplayer | Removes the specified player prefix/suffix. | false
### `BungeeCord`
Command | Permission | Description | Default
------------ | ------------- | ------------- | -------------
/tablist | tablist.help | Help commands. | false
/tablist reload (or rl) | tablist.reload | Reload the plugin. | false
/tablist toggle | tablist.toggle | Toggle on/off tab. | false
/tablist disable | tablist.disable | Disable the plugin. | false

## `Other Permissions`
### Bukkit
tablist.* - Allow all TabList permission.

tablist.onlinestaff - Online staff permission for %staff-online% placeholder.
### `BungeeCord`
none