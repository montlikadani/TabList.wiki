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

**remove-npc-name-from-tab** (Type: boolean) - Remove the NPC name from the tab.

**enable-fake-players** (Type: boolean) - Fake players that are on the tab.

**time-format** (Type: string) - Time format.

**custom-variables** (Type: section) - Custom variables.

**change-prefix-suffix-in-tablist:**

       enable (Type: boolean) - Enables to change prefix & suffix in player tablist.
       groups-refresh-interval (Type: int) - Groups refresh interval. (In ticks!)
       changing-type (Type: string) - Types: scoreboard, namer
         if scoreboard - max character is 16.
         if namer - max character unlimited.
      player-name-type (Type: string) - Types: name, displayname

**tablist-object-type:**

       enable (Type: boolean) - Enable ping & health tab.
       type (Type: string) - Tablist object type. (Types: ping, health)
       object-settings:
         ping:
           update-interval (Type: int) - Ping update interval.
           disabled-worlds (Type: stringlist) - The names of the worlds that do not show the ping tab are here.
         health:
           disabled-worlds (Type: stringlist) - In what worlds do you disable your health tab.
           blacklisted-players (Type: stringlist) - Blacklisted players who do not show the icon beside the player's name in the tab.

**tabname:**

       enable (Type: boolean) - Enables to change the player tab name.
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
       disabled-worlds (Type: stringlist) - The names of the worlds that do not show the tab are here.
       interval (Type: int) - Tab update time interval.
       header (Type: stringlist) - This is the tab header message.
       footer (Type: stringlist) - This is the tab footer message.
       per-world:
         enable - (Type: boolean) - Enables per world tab.
         <world_name>:
           header (Type: stringlist) - This is the tab header message.
           footer (Type: stringlist) - This is the tab footer message.
### `Bungee`
Full configuration: https://github.com/montlikadani/TabList/blob/master/bungeeconfig.yml

**time-format** (Type: string) - Time format.

**tablist:**

       enable - (Type: boolean) - Enables the tab.
       refresh-interval (Type: int) - Tab update time interval (in milliseconds).
       header (Type: stringlist) - This is the tab header message.
       footer (Type: stringlist) - This is the tab footer message.
       users:
         <player>:
           header (Type: stringlist) - This is the player tab header message.
           footer (Type: stringlist) - This is the player tab footer message.
       per-server:
         <server>:
           header (Type: stringlist) - This is the server tab header message.
           footer (Type: stringlist) - This is the server tab footer message.
           users:
             <player>:
               header (Type: stringlist) - This is the player tab header message.
               footer (Type: stringlist) - This is the server tab footer message.