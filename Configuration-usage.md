## `Configuration usage`
### `Bukkit`
Full configuration: https://github.com/montlikadani/TabList/blob/master/config.yml

# Index
### Settings
- [placeholderapi](https://github.com/montlikadani/TabList/wiki/Configuration#placeholderapi)
- [per-world-player-list](https://github.com/montlikadani/TabList/wiki/Configuration#per-world-player-list)
- [remove-npc-name-from-tab](https://github.com/montlikadani/TabList/wiki/Configuration#remove-npc-name-from-tab)
- [fake-players](https://github.com/montlikadani/TabList/wiki/Configuration#fake-players)
- [ignore-vanished-players-in-online-players](https://github.com/montlikadani/TabList/wiki/Configuration#ignore-vanished-players-in-online-players)
- [hide-player-from-tab-when-afk](https://github.com/montlikadani/TabList/wiki/Configuration#hide-player-from-tab-when-afk)
- [time-format](https://github.com/montlikadani/TabList/wiki/Configuration#time-format)
- [date-format](https://github.com/montlikadani/TabList/wiki/Configuration#date-format)
- [ping-placeholder-format](https://github.com/montlikadani/TabList/wiki/Configuration#ping-placeholder-format)
  - [good-ping](https://github.com/montlikadani/TabList/wiki/Configuration#good-ping)
  - [medium-ping](https://github.com/montlikadani/TabList/wiki/Configuration#medium-ping)
  - [bad-ping](https://github.com/montlikadani/TabList/wiki/Configuration#bad-ping)
- [custom-variables](https://github.com/montlikadani/TabList/wiki/Configuration#custom-variables)
- [change-prefix-suffix-in-tablist](https://github.com/montlikadani/TabList/wiki/Configuration#change-prefix-suffix-in-tablist)
  - [refresh-interval](https://github.com/montlikadani/TabList/wiki/Configuration#refresh-interval)
  - [hide-group-when-player-vanished](https://github.com/montlikadani/TabList/wiki/Configuration#hide-group-when-player-vanished)
  - [hide-group-when-player-afk](https://github.com/montlikadani/TabList/wiki/Configuration#hide-group-when-player-afk)
  - [use-essentials-nickname](https://github.com/montlikadani/TabList/wiki/Configuration#use-essentials-nickname)
  - [name-tag-visibility](https://github.com/montlikadani/TabList/wiki/Configuration#name-tag-visibility)
  - [use-external-scoreboard](https://github.com/montlikadani/TabList/wiki/Configuration#use-external-scoreboard)
  - [changing-type](https://github.com/montlikadani/TabList/wiki/Configuration#changing-type)

# Descriptions
### placeholderapi
This allows you to enable PlaceholderAPI compatibility to use all placeholders that found in PAPI.

> **[PAPI placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)**

### per-world-player-list
This allows you to display different tabs in different worlds.

### remove-npc-name-from-tab
Allows you to remove NPC names from the tablist after a few seconds. This will be ignored if you use a Citizens plugin.

### fake-players
Allows, to create fake players that only appear in the tablist.

### ignore-vanished-players-in-online-players
Allows, when you use the %online-players% placeholder, then counts hidden players in the placeholder or not.

### hide-player-from-tab-when-afk
This allows the player to hide from the tablist when the player is in afk.

⚠️ Attention!
This requires the Essentials plugin.
At this point, when the player is no longer afk, will not reset him to the tablist so the player will not appear.

### time-format
This allows you to specify the time for the %time% placeholder.

### date-format
This allows you to specify the date for the %date% placeholder.

### ping-placeholder-format
This allows you to specify the %ping% placeholder for how many values to change the color to a specific color.

### good-ping:
     color - Color of good ping.
     amount - Amount of good ping.

### medium-ping:
     color - Color of medium ping.
     amount - Amount of medium ping.

### bad-ping
Color of bad ping. (The bad ping value cannot be changed because if the ping value is greater than the medium value, it changes to the given color.)

### custom-variables
Here you can create custom placeholders that are text formats.

### change-prefix-suffix-in-tablist
Allows you to use the prefix & suffix on the tablist.

### refresh-interval
Timed update of groups on the tablist.

### hide-group-when-player-vanished
Allows you to hide the set group when the player is in vanish state.

### hide-group-when-player-afk
Allows you to hide the set group when the player is in afk.

### use-essentials-nickname
Allows you to use the nickname set by Essentials.

### name-tag-visibility
Allows you to hide the name tag for the player.

### use-external-scoreboard
Allows you to use the external scoreboard. You should change this to false when the user experiences some kind of error in changing the groups.

### changing-type
Scoreboard changing type. In this function, if the string value is namer, the sort priority does not work.

If you have a scoreboard value: between versions 1.8-1.12 the maximum usable character is 16 if you use version 1.13 and above for max. can be used between 32 or 64 characters.

If you are at the namer value: the character limit is undefined so any number of characters can fit.

**tablist-object-type:**

       enable (Type: boolean) - Enable ping, health tab & custom value.
       type (Type: string) - Tablist object type. (Types: ping, health)
       object-settings:
         ping:
           update-interval (Type: int) - Ping update interval.
           disabled-worlds (Type: stringlist) - The names of the worlds that do not show the ping tab are here.
         health:
           disabled-worlds (Type: stringlist) - In what worlds do you disable your health tab.
           blacklisted-players (Type: stringlist) - Blacklisted players who do not show the icon beside the player's name in the tab.
         custom:
           custom-value (Type: string) - Custom value to set the integer to tablist.
           refresh-interval (Type: int) - Custom object refresh time in seconds.
           disabled-worlds (Type: stringlist) - The names of the worlds that do not show the ping tab are here.

**tabname:**

       enable (Type: boolean) - Enables to change the player tab name.
       use-essentials-nickname (Type: boolean) - Change player tab name to Essentials nick name.
       max-name-length (Type: int) - Max letters allowed in tab name.
       clear-player-tabname-on-quit (Type: boolean) - Clear player tab name on server left.
       enable-color-code (Type: boolean) - Enables color coding for tab names. ("&")
       default-color:
         enable (Type: boolean) - Enables default color. (If the player has not written a color code, this color will be given by default.)
         color (Type: string) - Default color code.
       disabled-worlds (Type: stringlist) - Worlds can be disabled to use tab name.
       blacklist-names (Type: stringlist) - Blacklisted names.
       enable-other-changed-name-message (Type: boolean) - Enable message.
       other-changed-name-message (Type: string) - Message.

**tablist:**

       enable - (Type: boolean) - Enables the tab.
       hide-tab-when-player-vanished - (Type: boolean) - Enables to hide the tab when the player vanished.
       disabled-worlds (Type: stringlist) - The names of the worlds that do not show the tab are here.
       interval (Type: int) - Tab update time interval.
       header (Type: stringlist) - This is the tab header message.
       footer (Type: stringlist) - This is the tab footer message.
       per-world:
         enable - (Type: boolean) - Enables per world tab.
         enable-default-tab-if-world-not-specified - (Type: boolean) - Enables the default tab if the world not specified.
         <world_name>:
           header (Type: stringlist) - This is the tab header message.
           footer (Type: stringlist) - This is the tab footer message.
           per-player:
             enable - (Type: boolean) - Enables per player tab in the specified world.
             enable-default-tab-if-player-not-specified - (Type: boolean) - Enables the default tab if the player not specified.
             <player_name>:
               header (Type: stringlist) - This is the tab header message.
               footer (Type: stringlist) - This is the tab footer message.
       per-player:
         enable - (Type: boolean) - Enables per player tab.
         enable-default-tab-if-player-not-specified - (Type: boolean) - Enables the default tab if the player not specified.
         <player_name>:
           header (Type: stringlist) - This is the tab header message.
           footer (Type: stringlist) - This is the tab footer message.
       per-group:
         enable - (Type: boolean) - Enables per group tab.
         enable-default-tab-if-player-not-specified - (Type: boolean) - Enables the default tab if the group not specified.
         <groupname>:
           header (Type: stringlist) - This is the tab header message.
           footer (Type: stringlist) - This is the tab footer message.
### `Bungee`
Full configuration: https://github.com/montlikadani/TabList/blob/master/bungeeconfig.yml

**time-format** (Type: string) - Time format
**date-format** (Type: string) - Date format

**tablist:**

       enable - (Type: boolean) - Enables the tab.
       refresh-interval (Type: int) - Tab update time interval (in milliseconds).
       header (Type: stringlist) - This is the tab header message.
       footer (Type: stringlist) - This is the tab footer message.
       per-player:
         <player>:
           header (Type: stringlist) - This is the player tab header message.
           footer (Type: stringlist) - This is the player tab footer message.
       per-server:
         <server>:
           header (Type: stringlist) - This is the server tab header message.
           footer (Type: stringlist) - This is the server tab footer message.
           per-player:
             <player>:
               header (Type: stringlist) - This is the player tab header message.
               footer (Type: stringlist) - This is the server tab footer message.