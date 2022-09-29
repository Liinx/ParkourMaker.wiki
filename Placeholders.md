## Locale Placeholders
This placeholders are only meant to be used inside the Parkour Maker config files, and may or may not work in other plugins.

* `%player-name%` - Players name.
* `%parkour-name%` - Name of the parkour map.
* `%checkpoint-name%` - Name of the checkpoint.
* `%checkpoint-position%` - Current position for checkpoint.
* `%fallzone-name%` - Name of the fall zone.
* `%cooldown%` - Time left for different cooldowns used.
* `%type%` - Relevant command type.
* `%command%` - Command that is being executed on the player.
* `%number%` - Relevant number requirement.
* `%line%` - Represents sign line.
* `%line-text%` - Represents text in sign line.
* `%command-usage%` - Proper usage of the command.
* `%command-message%` - Help message to the related command.
* `%command-alias%` - All command aliases.
* `%amount%` - Relevant amount.
* `%run-time%` - Relevant player time it took to complete a map.
* `%identifier%` - Used in delete command for describing a feature.
* `%map-display-name%` - Used only for set map display name command.
* `%nl%` - Line separator.

## Placeholder API Supported Placeholders
This placeholder will work with other plugins as well as within the config files of Parkour Maker.

*  `%parkourmaker_player_name%` - Players name.
*  `%parkourmaker_parkour_name%` - Name of the parkour map.
*  `%parkourmaker_current_checkpoint%` - Name of the checkpoint.
*  `%parkourmaker_current_checkpoint_position%` - Current position for checkpoint. 
*  `%parkourmaker_join_cooldown%` - Join cooldown time left.
*  `%parkourmaker_reward_cooldown%` - Reward cooldown time left.
*  `%parkourmaker_start_message%` - Parkour map start message.
*  `%parkourmaker_finish_message%` - Parkour map finish message.
*  `%parkourmaker_map_join_cooldown%` - Parkour map join cooldown.
*  `%parkourmaker_map_reward_cooldown%` - Parkour map reward cooldown.
*  `%parkourmaker_best_time_<map-name>.<player-name>%` - Best time for specified player for specified map.
*  `%parkourmaker_leaderboard_<map-name>.<position>%` - Player on the current position for specified map.

`<map-name>` should be replaced by the default map name for the map you want to parse from.<br>
`<position>` should be replaced with the number depending on which position you want to show.<br>
`player-name` should be replaced with a player name for who you wish to display best time.<br>

## MVdWPlaceholderAPI Supported Placeholders
This placeholder will work trough PAPI allowing you same functionality with MVdWPlaceholderAPI as well.

*  `{placeholderapi_parkourmaker_player_name}` - Players name.
*  `{placeholderapi_parkourmaker_parkour_name}` - Name of the parkour map.
*  `{placeholderapi_parkourmaker_current_checkpoint}` - Name of the checkpoint.
*  `{placeholderapi_parkourmaker_current_checkpoint_position}` - Current position for checkpoint. 
*  `{placeholderapi_parkourmaker_join_cooldown}` - Join cooldown time left.
*  `{placeholderapi_parkourmaker_reward_cooldown}` - Reward cooldown time left.
*  `{placeholderapi_parkourmaker_start_message}` - Parkour map start message.
*  `{placeholderapi_parkourmaker_finish_message}` - Parkour map finish message.
*  `{placeholderapi_parkourmaker_map_join_cooldown}` - Parkour map join cooldown.
*  `{placeholderapi_parkourmaker_map_reward_cooldown}` - Parkour map reward cooldown.
*  `{parkourmaker_best_time_<map-name>.<player-name>}` - Best time for specified player for specified map.
*  `{parkourmaker_leaderboard_<map-name>.<position>}` - Player on the current position for specified map.
