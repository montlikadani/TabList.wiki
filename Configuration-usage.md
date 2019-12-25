## `Configuration usage`
### `Bukkit`
Full configuration: https://github.com/montlikadani/TabList/blob/master/config.yml

# Index
### Settings
- [placeholderapi](https://github.com/montlikadani/TabList/wiki/Configuration-usage#placeholderapi)
- [per-world-player-list](https://github.com/montlikadani/TabList/wiki/Configuration-usage#per-world-player-list)
- [fake-players](https://github.com/montlikadani/TabList/wiki/Configuration-usage#fake-players)
- [ignore-vanished-players-in-online-players](https://github.com/montlikadani/TabList/wiki/Configuration-usage#ignore-vanished-players-in-online-players)
- [hide-player-from-tab-when-afk](https://github.com/montlikadani/TabList/wiki/Configuration-usage#hide-player-from-tab-when-afk)
- [placeholder-format](https://github.com/montlikadani/TabList/wiki/Configuration-usage#placeholder-format)
  - [afk-status](https://github.com/montlikadani/TabList/wiki/Configuration-usage#afk-status)
    - [show-in-right-or-left-side](https://github.com/montlikadani/TabList/wiki/Configuration-usage#show-in-right-or-left-side)
    - [show-player-group](https://github.com/montlikadani/TabList/wiki/Configuration-usage#show-player-group)
  - [time-format](https://github.com/montlikadani/TabList/wiki/Configuration-usage#time-format)
  - [date-format](https://github.com/montlikadani/TabList/wiki/Configuration-usage#date-format)
  - [ping](https://github.com/montlikadani/TabList/wiki/Configuration-usage#ping)
    - [good-ping](https://github.com/montlikadani/TabList/wiki/Configuration-usage#good-ping)
    - [medium-ping](https://github.com/montlikadani/TabList/wiki/Configuration-usage#medium-ping)
    - [bad-ping](https://github.com/montlikadani/TabList/wiki/Configuration-usage#bad-ping)
  - [tps](https://github.com/montlikadani/TabList/wiki/Configuration-usage#tps)
    - [good-tps](https://github.com/montlikadani/TabList/wiki/Configuration-usage#good-tps)
    - [medium-tps](https://github.com/montlikadani/TabList/wiki/Configuration-usage#medium-tps)
    - [bad-tps](https://github.com/montlikadani/TabList/wiki/Configuration-usage#bad-tps)
- [custom-variables](https://github.com/montlikadani/TabList/wiki/Configuration-usage#custom-variables)
- [change-prefix-suffix-in-tablist](https://github.com/montlikadani/TabList/wiki/Configuration-usage#change-prefix-suffix-in-tablist)
  - [refresh-interval](https://github.com/montlikadani/TabList/wiki/Configuration-usage#refresh-interval)
  - [enable-animation](https://github.com/montlikadani/TabList/wiki/Configuration-usage#enable-animation)
  - [disabled-worlds](https://github.com/montlikadani/TabList/wiki/Configuration-usage#disabled-worlds)
  - [use-vault-group-names](https://github.com/montlikadani/TabList/wiki/Configuration-usage#use-vault-group-names)
  - [hide-group-when-player-vanished](https://github.com/montlikadani/TabList/wiki/Configuration-usage#hide-group-when-player-vanished)
  - [hide-group-when-player-afk](https://github.com/montlikadani/TabList/wiki/Configuration-usage#hide-group-when-player-afk)
  - [use-essentials-nickname](https://github.com/montlikadani/TabList/wiki/Configuration-usage#use-essentials-nickname)
  - [use-displayname](https://github.com/montlikadani/TabList/wiki/Configuration-usage#use-displayname)
  - [changing-type](https://github.com/montlikadani/TabList/wiki/Configuration-usage#changing-type)
- [tablist-object-type](https://github.com/montlikadani/TabList/wiki/Configuration-usage#tablist-object-type)
  - [type](https://github.com/montlikadani/TabList/wiki/Configuration-usage#type)
  - [object-settings](https://github.com/montlikadani/TabList/wiki/Configuration-usage#object-settings)
- [tabname](https://github.com/montlikadani/TabList/wiki/Configuration-usage#tabname)
  - [use-essentials-nickname](https://github.com/montlikadani/TabList/wiki/Configuration-usage#use-essentials-nickname-1)
  - [max-name-length](https://github.com/montlikadani/TabList/wiki/Configuration-usage#max-name-length)
  - [clear-player-tabname-on-quit](https://github.com/montlikadani/TabList/wiki/Configuration-usage#clear-player-tabname-on-quit)
  - [enable-color-code](https://github.com/montlikadani/TabList/wiki/Configuration-usage#enable-color-code)
  - [default-color](https://github.com/montlikadani/TabList/wiki/Configuration-usage#default-color)
## Bungee
- [time-zone](https://github.com/montlikadani/TabList/wiki/Configuration-usage#time-zone)
- [time-format](https://github.com/montlikadani/TabList/wiki/Configuration-usage#time-format-1)
- [date-format](https://github.com/montlikadani/TabList/wiki/Configuration-usage#date-format-1)

# Descriptions
### placeholderapi
`This allows you to enable PlaceholderAPI compatibility to use all placeholders that found in PAPI.`

> **[PAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders)**

### per-world-player-list
`This allows you to display different tabs in different worlds.`

### fake-players
`Allows, to create fake players that only appear in the tablist.`

### ignore-vanished-players-in-online-players
`Allows, when you use the %online-players% placeholder, then counts hidden players in the placeholder or not.`

### hide-player-from-tab-when-afk
```
This allows the player to hide from the tablist when the player is in afk.

⚠️ Attention!
This requires the Essentials plugin.
At this point, when the player is no longer afk, will not reset him to the tablist so the player will not appear.
```
### placeholder-format
### afk-status
Allows us to show the afk-status name for players in the player list.
### show-in-right-or-left-side
Allows to show the afk-format name in right or left side.
### show-player-group
Allows us to show the player group if the player is in afk.
### time-format
`This allows you to specify the time for the %time% placeholder.`
### date-format
`This allows you to specify the date for the %date% placeholder.`
### ping
`This allows you to specify the %ping% placeholder for how many values to change the color to a specific color.`
### good-ping
     color - Color of good ping.
     amount - Amount of good ping.
### medium-ping
     color - Color of medium ping.
     amount - Amount of medium ping.
### bad-ping
`Color of bad ping. (The bad ping value cannot be changed because if the ping value is greater than the medium value, it changes to the given color.)`
### tps
`This allows you to specify the %tps% placeholder for how many values to change the color to a specific color.`
### good-tps
     color - Color of good tps.
     amount - Amount of good tps.
### medium-tps
     color - Color of medium tps.
     amount - Amount of medium tps.
### bad-tps
`Color of tps ping. (The bad tps value cannot be changed because if the tps value is less than the medium value, it changes to the given color.)`

### custom-variables
`Here you can create custom placeholders that are text formats.`

### change-prefix-suffix-in-tablist
`Allows you to use the prefix & suffix on the tablist.`

### refresh-interval
```
Timed update of groups on the tablist.
If the **enable-animation** is enabled, then counting in ticks. If false, counts in seconds.
```

### enable-animation
```
This option allows animations for groups to use the **%anim:animName%** placeholder.

**What if I allow it?**

If enabled, the update interval will change to **tick**, so it will not update in seconds. 20 tick = 1 second
```
### disabled-worlds
```
This allows to disable the tablist groups in the given worlds.

    use-as-whitelist (true/false)
      # Use the list as white list or not?
      # If true - Using the white list option and all worlds should be given to the list to show in the specified worlds.
      # If false (default) - Using the disabled list option and if a world is given in the list the groups will be disabled in that world.
```

### use-vault-group-names
`Allows to use the Vault group names in groups to ignore permission checking.`

### hide-group-when-player-vanished
`Allows you to hide the set group when the player is in vanish state.`

### hide-group-when-player-afk
`Allows you to hide the set group when the player is in afk.`

### use-essentials-nickname
```
Allows you to use the nickname with tablist groups set by Essentials.
```

### use-displayname
`Allows you to use the display name like on chat instead of groups.`

### changing-type
```
Scoreboard changing type. In this function, if the string value is namer, the sort priority does not work.

If you have a scoreboard value: between versions 1.8-1.12 the maximum usable character is 16 if you use version 1.13 and above for max. can be used between 32 or 64 characters.

If you are at the namer value: the character limit is undefined so any number of characters can fit.
```
### tablist-object-type
`Allows you to display the current health or ping value next to the player's name.`

### type
`Types of tablist object.`

Types: ping, health, custom

> ping - displays the player's current ping value

> health - displays the player's current health duration

> custom - you can use any placeholder in ONLY interval format (example: %player_ping%: 5, NOT double number like this: 5.6)

### object-settings
`Settings for ping, health or custom objects.`

    ping:
      update-interval - Ping update interval in seconds.
      disabled-worlds - The names of the worlds that do not show the ping tab are here.
    health:
      disabled-worlds - In what worlds do you disable your health tab.
      blacklisted-players - Blacklisted players who do not show the icon beside the player's name in the tab.
    custom:
      custom-value - Custom value to set the integer to tablist.
      refresh-interval - Custom object refresh time in seconds.
      disabled-worlds - The names of the worlds that do not show the ping tab are here.

### tabname
`Allows you to use tab name to change player name on tablist.`

### use-essentials-nickname
`Allows you to use the nickname set by Essentials.`

### max-name-length
`Value that determines the maximum number of characters that can be written so that there is no leakage on the tablist.`

### clear-player-tabname-on-quit
`Allows you to delete the player-defined name that is saved in the database.`

### enable-color-code
`Allows the player to use color codes for his name.`

### default-color
`Enables the player to change the color to be set if the player has not specified a color for his name.`

       color - Default color code.
       disabled-worlds - Worlds can be disabled to use tab name command.
       blacklist-names - Blacklisted names that the player not use.

## Tablist usage moved to [TabList Usage](https://github.com/montlikadani/TabList/wiki/TabList-Usage).

### `Bungee`
Full configuration: https://github.com/montlikadani/TabList/blob/master/bungeeconfig.yml

### time-zone
`Allows you to specify your time zone to display the current time in your zone.`

### time-format
`This allows you to specify the time for the %time% placeholder.`

### date-format
`This allows you to specify the date for the %date% placeholder.`

## Tablist usage moved to [TabList Usage](https://github.com/montlikadani/TabList/wiki/TabList-Usage).