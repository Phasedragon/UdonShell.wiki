A number is an [argument](https://github.com/Phasedragon/VTools/wiki/Arguments) that can be defined as simply as 2.4 or 50, but they also include some extra features in order to construct more complicated commands.

* `r(number):(number)` returns a random number using the two numbers as a minimum and maximum.

example: `tp 0,r5:10,0` teleports the player to a random location between 0,5,0 and 0,10,0

* `p` returns the number of players in the instance.

* `i` returns the player's index within the list of players.

example: `tp @a i,0,0` will teleport all players lined up by their order of joining

* `t(number)` returns the result of (time since level load) modulo (input number)

example: `tp 0,t5,0` teleports the player to a location between 0,0,0 and 0,5,0 depending on their time since level load.

Modulo is an operation which divides A (dividend) by B (divisor) and returns the remainder. It can be used in functions where you want something to change over time but continually loop. This is a temporary shortcut until the number argument accepts math. The most common way to use time would most likely involve the modulo function so it is hard coded in.