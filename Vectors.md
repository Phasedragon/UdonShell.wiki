A vector is an [argument](https://github.com/Phasedragon/VTools/wiki/Arguments) that can be defined in many different ways. The syntax is similar to defining targets, but there are some exceptions. You cannot define a vector using targets that may represent multiple players. For that reason, both @a and @f are not usable in this situation.

* Any player name, not case sensitive, can be partial

* Any location, such as red, green, or blue. use help locations to get a full list

* `@S` self

* `@E` the person who executed the command

* `@M` master

* `(number,number,number)` Raw coordinates

***

note that in the case of defining a vector, @s is referring to each person who is receiving the command individually. That means the command

`teleport @a @s`

will not change anything, because every player will simply be teleported back to themselves. If you want to refer to the person executing the command, use @e. For example executing the command

`teleport @a @e`

will correctly teleport everyone to you.


***

Vectors can be constructed in more detail using math. All mathematical operations are conducted **left to right** but can be further controlled using parentheses.

Between two vectors, the following operations are available:

`+` Addition

`-` Subtraction

`*` Multiplication

Between a vector and a number, the following operations are available:

`/` Division

`*` Multiplication

See [numbers](https://github.com/Phasedragon/VTools/wiki/Numbers) page to see what operations can be done between two numbers


`teleport @a red+0,5,0`

will teleport everyone to 5 meters above the red location.

`teleport @s red+blue/2`

will teleport yourself to the half way point between red and blue.

`velocity 

***
Space modifiers can be used to define the space that raw coordinates work within.

* `#` will be relative to the rotation
* `~` will be relative to both position and rotation

`velocity @a #0,10,10`

The left side is left blank, so it will default to the person receiving the command. This command will launch everyone 10 meters per second upwards and 10 meters per second forwards in the direction they are looking.

`tp @s~0,0,10`

Will teleport the player 10 meters straight ahead

***

Vector functions allow you to create a vector with more complex behaviour.

`normalize:(vector)` will return a vector with it's length clamped to 1. `normalize:0,5,0` will turn into `0,1,0`.

`raycast:(point):(direction):(range)` will create a raycast with the listed properties and return the hit point of the raycast.

`spherecast:(point):(direction):(radius):(range)` will create a spherecast with the listed properties and return the hit point of the raycast.