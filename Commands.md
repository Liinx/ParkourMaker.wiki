## Commands

Before going over all of the available commands heres a few rules to keep in mind that should make things easier to understand.<br>
All commands start with `PM` prefix but can also be replaced by `ParkourMaker, Parkour` aliases, prefix and commands are not case sensitive.<br>
All arguments that are surrounded by **`< >`** are **required** and cannot be skipped.<br>
All arguments that are surrounded by **`[ ]`** are **optional** and are not required for command to work.<br>

### List of all the available commands

#### **Admin Commands:**

`/PM SetLobby` - Sets the lobby location for the all parkour maps.<br>
`/PM CreateParkour <Name>` - Used to create parkour map with the given name, keep in mind that name has to be **unique**.<br>
`/PM SetDisplayName <Name>` - Sets display name for the currently edited map that will be used in messages.<br>
`/PM SetStart` - Sets the starting point for the map you are currently editing on the same spot where you are standing.<br>
`/PM SetFinish <Type>` - Sets finish point for the map you are currently editing based on the type you put.<br>
`/PM SetFinishTeleprt` - Sets location where player will be teleported after finishing currently edited map.<br>
`/PM AddCheckpoint <Type> <Position> [Name]` - Adds the checkpoint for the currently edited map on the given position.<br>
`/PM AddFallzone <Name>` - Adds the fall zone for the currently edited map.<br>
`/PM AddReward <Command>` - Adds reward for the currently edited map in a form of a command.<br>
`/PM SetRewardType <Type>` - Sets rewarding type for the currently edited map.<br>
`/PM SetCooldown <Type> <Amount>` - Sets cooldown for ether joining or receiving rewards for the currently edited map.<br>
`/PM SetStartMessage <Message>` - Sets tittle message that will be displayed at the start of the currently edited map.<br>
`/PM SetFinishMessage <Message>` - Sets tittle message that will be displayed at the finish of the currently edited map.<br>
`/PM SetAttempts <Amount>` - Sets the amount of attempts a player has for the currently edited map.<br>
`/PM AddSignText <Line> <Text>` - Sets certain line for parkour join sign for the currently edited map.<br>
`/PM EditMap [Name]` - Enters the specified map editor mode or exit if already in one.<br>
`/PM Delete <Feature> [Identifier]` - Can be used to deletes a certain feature of a parkour map or the entire map.<br>
`/PM Toggle <Name>` - Disabled or enabled map for player to be able to play it.<br>
`/PM Reload` - Reloads the plugin config, messages and map files.<br>

#### **User Commands:**

`/PM Lobby` - Teleport a player to the lobby location.<br>
`/PM List` - Displays all parkour maps.<br>
`/PM Info` - Displays information about a parkour maps.<br>
`/PM Join <Name>` - Joins a named parkour map if its enabled.<br>
`/PM Time <MapName/PlayerName> [PlayerName]` - Displays best time for maps or players.<br>
`/PM Checkpoint` - Teleports player to the latest checkpoint if hes in the map<br>
`/PM Help` - Displays help page with all the commands.<br>

