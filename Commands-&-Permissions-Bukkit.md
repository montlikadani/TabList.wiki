## Explanation
< > = required arguments

[ ] = optional arguments

( ) = command shortcuts

#  Commands & Permissions for Bukkit
Command | Permission | Description
------------ | ------------- | -------------
/tablist (or /tl) | tablist.plugininfo | Main plugin info
/tl help | tablist.help | Full commands list
/tl reload | tablist.reload | Reloads the plugin
/tl toggle | tablist.toggle | Toggle on/off the tab for player
/tl toggle all | tablist.toggle.all | Toggle on/off the tab for all online players.
/tabname (or /tname) <_name_> | tablist.tabname | Changes your's tab name.
/tname [player] [name] | tablist.tabname.other | Change other tab name.
/tname reset | tablist.reset | Reset your tab name to the original name.
/tname reset [player] | tablist.reset.other | Reset other player tab name.
/tl get | tablist.get | Getting your tab name.
/tl get [player] | tablist.get.other | Getting other player tab name.
/tl fakeplayers | tablist.fakeplayers | Lists all fake player commands.
/tl fakeplayers add <_name_> | tablist.fakeplayers.add | Adds a fake player to the tablist.
/tl fakeplayers remove <_name_> | tablist.fakeplayers.remove | Removes a fake player from tablist.
/tl fakeplayers setskin <_name_> <_realUUID_> | tablist.fakeplayers.setskin | Sets the real player skin for the given fake player.
/tl fakeplayers setping <_name_> <_pingAmount_> | tablist.fakeplayers.setping | Sets the ping for the given fake player.
/tl fakeplayers list | tablist.fakeplayers.list | Lists all fake players.
/tl setprefix <_player/group_> <_prefix_> | tablist.setprefix | Sets the specified player/group prefix.
/tl setsuffix <_player/group_> <_suffix_> | tablist.setsuffix | Sets the specified player/group suffix.
/tl setpriority <_player/group_> <_priority_> | tablist.setpriority | Sets the specified player/group sorting priority.
/tl removegroup <_player_> | tablist.removegroup | Removes the specified group.


#  Another Permissions
`tablist.*` - Allow all TabList permissions.

`tablist.onlinestaff` - If you use %staff-online% placeholder, it will only count players with this permission. (And server operators by default)
