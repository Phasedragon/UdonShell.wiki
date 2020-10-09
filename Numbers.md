A number is an [argument](https://github.com/Phasedragon/UdonShell/wiki/Arguments) that can be defined as simply as 2.4 or 50, but they also include some extra features in order to construct more complicated commands.

A number can be constructed with math, using the following operators:

`+` Addition

`-` Subtraction

`*` Multiplication

`/` Division

`%` Modulo

`^` Power

For example: `5*5+5 = 30`

***

All operators are calculated **left to right** but this can be controlled through the use of parentheses

For example: `5*(5+5) = 125`

***

The following variables can be used within a number argument to add extra versatility.

* `random:(number):(number)` returns a random number using the two numbers as a minimum and maximum.

example: `tp 0,random:5:10,0` teleports the player to a random location between 0,5,0 and 0,10,0

* `numplayers` returns the number of players in the instance.

* `indexofplayer` returns the player's index within the list of players.

example: `tp @a indexofplayer,0,0` will teleport all players lined up by their order of joining

* `timesincelevelload` returns the time since level load

example: `tp 0,(timesincelevelload%5),0` teleports the player to a location between 0,0,0 and 0,5,0 depending on their time since level load