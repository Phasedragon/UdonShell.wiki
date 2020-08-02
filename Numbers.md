A number is an [argument](https://github.com/Phasedragon/VTools/wiki/Arguments) that can be defined as simply as 2.4 or 50, but they also include some extra features in order to construct more complicated commands.

All of the below can be shortened, for example 'rand' will behave the same as 'random' and 't' will behave the same as 'timesincelevelload'

* `random:(number):(number)` returns a random number using the two numbers as a minimum and maximum.

example: `tp 0,random:5:10,0` teleports the player to a random location between 0,5,0 and 0,10,0

* `numplayers` returns the number of players in the instance.

* `indexofplayer` returns the player's index within the list of players.

example: `tp @a indexofplayer,0,0` will teleport all players lined up by their order of joining

* `timesincelevelload` returns the time since level load

example: `tp 0,(timesincelevelload%5),0` teleports the player to a location between 0,0,0 and 0,5,0 depending on their time since level load