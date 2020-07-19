A vector is an [argument](https://github.com/Phasedragon/VTools/wiki/Arguments) that can be defined in many different ways. The syntax is similar to defining targets, but there are some exceptions. You cannot define a vector using targets that may represent multiple players. For that reason, both @a and @f are not usable in this situation.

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