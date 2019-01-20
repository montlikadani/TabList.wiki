## `Configuration usage`
### `Bukkit`
Full configuration: https://github.com/montlikadani/TabList/blob/master/config.yml

> TYPES:

>      string - message

>      boolean - true/false

>      int - integer

>      stringlist - string list

>      section - configuration section

**placeholderapi** (Type: boolean) - Use the PlaceholderAPI plugin for the plugin.

**per-world-player-list** (Type: boolean) - Different playerlist in different world.

**remove-npc-name-from-tab** (Type: boolean) - Remove the NPC name from the tab. (Ignoring when the Citizens plugin has installed)

**enable-fake-players** (Type: boolean) - Fake players that are on the tab.

**time-format** (Type: string) - Time format

**date-format** (Type: string) - Date format

**ping-placeholder-format:**

       enable (Type: boolean) - Enables the ping placeholder format. (%ping%)
       good-ping:
         color (Type: string) - Color of good ping.
         amount (Type: int) - Amount of good ping.
       medium-ping:
         color (Type: string) - Color of medium ping.
         amount (Type: int) - Amount of medium ping.
       bad-ping (Type: string) - Color of bad ping.

**custom-variables** (Type: section) - Custom variables.

**change-prefix-suffix-in-tablist:**

       enable (Type: boolean) - Enables to change prefix & suffix in player tablist.
       refresh-interval (Type: int) - Refresh interval in seconds.
       hide-group-when-player-vanished (Type: boolean) - Hide player group in tablist when the player is vanished?
       hide-group-when-player-afk (Type: boolean) - Hide player group in tablist when the player is afk?
       use-essentials-nickname (Type: boolean) - Change player tab name to Essentials nick name.
       name-tag-visibility (Type: string) - Hide name tag visibility of the player.
       use-external-scoreboard (Type: boolean) - You can only change it to false if you experience a problem by changing the group prefix and suffix.
       changing-type (Type: string) - Types: scoreboard, namer
         if scoreboard - max character is 16 (if use 1.13 version max. 32).
         if namer - max character unlimited.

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