Target selectors are a way to define specific players or a group of players with more advanced methods. 

* `[distance:(vector):(number)]` 

selects all players within the specified radius of a vector

example: `tp [distance:@e:5] red` will teleport all players within 5 meters of yourself to the red location

* `[exact:(Playername)]` 

selects a player only if the name matches exactly, as opposed to the normal method which will automatically guess based on partial entries. This is useful for if you need triggers to only fire for specific people and 

example: `[exact:phasedragon]`

* `[index:(number)]`

selects players by their zero-based index within the player list. Use the command `listplayers` to see all players and their index.

example: `tp [index:4] red` teleports the 5th player to the red location

You can add as many players as you want to the index selector, separated by commas.

example: `tp [index:0,1,2,5] red` teleports the first, second, third, and 6th player to the red location