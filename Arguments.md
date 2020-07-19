### Target

Used to target a player or group of players. A target can be defined with

* Any player name, not case sensitive, can be partial

* `@A` all players in the instance

* `@S` self

* `@E` the person who executed the command

* `@M` master

* `@L` late joiners

* `@O` all ops

* `@F` [focused players](https://github.com/Phasedragon/VTools/wiki/Focus)

* [Target Selectors](https://github.com/Phasedragon/VTools/wiki/Target-Selectors)


***
Multiple targets can be added or subtracted together in order to fine tune exactly who you want to target.

`@a-@e` selects everyone in the instance except the player executing the command

`@m+@e` selects the master and the player executing the command


***
In the case of defining a target, @s refers to the person executing the command. Unlike when defining a [vector](https://github.com/Phasedragon/VTools/wiki/Vectors) it is functionally identical to @e when defining a target.

`tp @s red` will teleport you to the red location

`tp @e red` will also teleport you to the red location

### Vector

Used to define a position or direction. Made up of multiple numbers. The syntax is similar to defining targets, but there are some exceptions. You cannot define a vector using targets that may represent multiple players. For that reason, both @a and @f are not usable in this situation.

* Any player name, not case sensitive, can be partial

* Any location, such as red, green, or blue. use help locations to get a full list

* `@S` self

* `@E` the person who executed the command

* `@M` master

* `(number,number,number)` Raw coordinates


***
For convenience, raw coordinates can be defined as simply as `0,10,0` however they must be surrounded by parentheses if you want to include a negative sign, like so `(0,0,-10)`

***

note that in the case of defining a vector, @s is referring to each person who is receiving the command individually. That means the command

`teleport @a @s`

will not change anything, because every player will simply be teleported back to themselves. If you want to refer to the person executing the command, use @e. For example executing the command

`teleport @a @e`

will correctly teleport everyone to you.


***

Vectors can be added and subtracted together, or multiplied and divided with a number. All mathematical operations are conducted **left to right.**

`teleport @a red+0,5,0`

will teleport everyone to 5 meters above the red location.

`teleport @s red+blue/2`

will teleport yourself to the half way point between red and blue.


***
Space modifiers can be used to define the space that raw coordinates work within.

* `~` will be relative to the position
* `#` will be relative to the rotation
* `^` will be relative to both position and rotation

`@e^0,0,10`

Will define a position 10 meters straight ahead of where the executor of the command is looking.

`tp @a ~0,10,0`

The left side is left blank, so it will default to the person receiving the command. It is functionally equivalent to `tp @a @s~0,10,0` This command will teleport everyone 10 meters directly upwards relative to their current position.

`velocity #0,0,20`

The # space modifier rotates the coordinates by the defined target's rotation. This command would launch the player 20 meters per second in the direction that player is facing.

### Number

A number is an [argument](https://github.com/Phasedragon/VTools/wiki/Arguments) that can be defined as simply as 2.4 or 50, but they also include some extra features in order to construct more complicated commands.

* `r(number):(number)` returns a random number using the two numbers as a minimum and maximum.

example: `tp 0,r5:10,0` teleports the player to a random location between 0,5,0 and 0,10,0

* `p` returns the number of players in the instance.

* `i` returns the player's index within the list of players.

example: `tp @a i,0,0` will teleport all players lined up by their order of joining

* `t(number)` returns the result of (time since level load) modulo (input number)

example: `tp 0,t5,0` teleports the player to a location between 0,0,0 and 0,5,0 depending on their time since level load.

Modulo is an operation which divides A (dividend) by B (divisor) and returns the remainder. It can be used in functions where you want something to change over time but continually loop.

***

* [Variable](https://github.com/Phasedragon/VTools/wiki/Set-and-Send)

Used to define the name of the variable you want to set in the set command.

* [Command](https://github.com/Phasedragon/VTools/wiki/Set-and-Send)

Used to define command you want to send in the send command.

* Dice `(number)d(number)` 

Used in the roll command to define a number of dice and their values. 

Example: `roll 2d10` will roll 2 10-sided dice.

* avatarID

Used in the avatar command to define what avatar you want the player to switch to.

Example: `avatar @a avtr_44c0a091-8a98-4467-af04-a2f6110391ae` will turn everyone into a brush.

note that the [alias](https://github.com/Phasedragon/VTools/wiki/Aliases) feature is very useful for avatarIDs so that you don't have to copy and paste the ID every time.

* Color `(number),(number),(number),(number)`

Used in the logcolor command to change the color of text. Last number is optional

Numbers are clamped between 0 (minimum) and 1 (maximum)

the four numbers define red, green, blue, and opacity respectively.

Example: `logcolor 1,0,0,1` will turn the log red.