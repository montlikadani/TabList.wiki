## `Configuration usage`
Full configuration: https://github.com/montlikadani/TabList/blob/master/config.yml

> TIPS:

>      string - message

>      boolean - true/false

>      int - integer

>      stringlist - string list

**placeholderapi** (Type: boolean) - Use the PlaceholderAPI plugin for the plugin.

**remove-npc-name-from-tab** (Type: boolean) - Remove the NPC name from the tab.

**ping-tab:**

       enable (Type: boolean) - Enable ping tab.
       interval (Type: int) - Ping update interval.
       disabled-worlds (Type: stringlist) - The names of the worlds that do not show the ping tab are here.

**nick-enable** (Type: boolean) - Enable nick name command.

**nick-length** (Type: int) - How much should the max. nickname character.

**log-nicknames** (Type: boolean) - This will save the nickname if the player has changed it.

**blacklist-nicknames** (Type: stringlist) - Names need to be used that they can not use as nicknames.

**change-tablist-name** (Type: boolean) - This changes the player's name on the tab.

**change-displayname** (Type: boolean) - This changes the player's name on the chat.

**clear-player-nick-on-quit** (Type: boolean) - This will delete the player's nickname when logging out of the server.

**default-nick-color:**

       displayname:
         enable (Type: boolean) - This is the default color setting.
         default-color (Type: string) - This is the default color code.
       tablist:
         enable (Type: boolean) - This is the default color setting.
         default-color (Type: string) - This is the default color code.

**enable-color-code:**

       chat (Type: boolean) - Enable color code to the chat.
       tablist (Type: boolean) - Enable color code to the tab.

**other-player-changed-nickname-message-enable** (Type: boolean) - Allows the op player to change the player's nickname.

**other-player-changed-nick-message** (Type: string) - Message when change the player's nickname.

**health-tab:**

       enable (Type: boolean) - Enables the tab on your health.
       disabled-worlds (Type: stringlist) - In what worlds do you disable your health tab.

**tablist:**

       enable - (Type: boolean) - Enables the tab.
       disabled-worlds (Type: stringlist) - The names of the worlds that do not show the tab are here.
       interval (Type: int) - Tab update time interval.
       header (Type: stringlist) - This is the tab header message.
       footer (Type: stringlist) - This is the tab footer message.