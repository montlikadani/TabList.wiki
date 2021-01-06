## Explanation
< > = required arguments

[ ] = optional arguments

( ) = command shortcuts

#  Commands & Permissions for Bukkit
Command | Permission | Description
------------ | ------------- | -------------
/tablist (or /tl) | - | Main plugin info
/tl help | tablist.help | Full commands list
/tl reload | tablist.reload | Reloads the plugin
/tl toggle | tablist.toggle | Toggle on/off the tab for player
/tl toggle all | tablist.toggle.all | Toggle on/off the tab for all online players.
/tl fakeplayers | tablist.fakeplayers | Lists all fake player commands.
/tl fakeplayers add <_name_> | tablist.fakeplayers | Adds a fake player to the tablist.
/tl fakeplayers rename <_name_> <_newname_> | tablist.fakeplayers | Renames the given fake player to the new name.
/tl fakeplayers setdisplayname <_name_> <_displayname_> | tablist.fakeplayers | Sets the display name of the given fake player.
/tl fakeplayers remove <_name_> | tablist.fakeplayers | Removes a fake player from tablist.
/tl fakeplayers setskin <_name_> <_realUUID_> | tablist.fakeplayers | Sets the real player skin for the given fake player.
/tl fakeplayers setping <_name_> <_pingAmount_> | tablist.fakeplayers | Sets the ping for the given fake player.
/tl fakeplayers list | tablist.fakeplayers | Lists all fake players.
/tl setprefix <_player/group_> <_prefix_> | tablist.setprefix | Sets the specified player/group prefix.
/tl setsuffix <_player/group_> <_suffix_> | tablist.setsuffix | Sets the specified player/group suffix.
/tl removegroup <_player_> | tablist.removegroup | Removes the specified group.


#  Another Permissions
`tablist.*` - Allow all TabList permissions.

`tablist.onlinestaff` - If you use %staff-online% placeholder, it will only count players with this permission. (And server operators by default)
