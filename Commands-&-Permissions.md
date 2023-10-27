There are two available commands, **/enderpouch**, and **/ender**.

Subcommands are as follows:

<br />

`/enderpouch give [player] [flags]`

This command is used to give players the ender pouch item. This requires the `enderpouch.give` permission.
- If no player or flags are specified, the pouch will be given to the command executor, and the player who received the pouch will be notified.
- If a player is specified, and no flags are specified, the pouch will be given to the specified player, and they will be notified.
- If the the `-s` flag is specified, the player who receives the pouch will not be notified.

<br />

`/enderpouch open [player]` `/enderchest` `/ec`

This command is used to open ender chests.  This requires the permission `enderpouch.open`
- If no player is specified, the command executor will open their own enderchest.
- If a player is specified, the command executor will open the specified player's enderchest **and they will be able to edit it (move/take items)**. This requires the `enderpouch.open.others` permission.

<br />

`/enderpouch reload`

This command reloads the plugin config as defined in the config.yml. This requires the `enderpouch.reload` permission.

<br />

`/enderpouch info`

This command gives some information about the plugin and the developer.