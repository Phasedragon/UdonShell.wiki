A vector can be defined in many different ways. The syntax is similar to defining targets, but there are some exceptions. You cannot define a vector using targets that may represent multiple players. For that reason, both @a and @f are not usable in this situation.

* Any player name, not case sensitive, can be partial

* Any location, such as red, green, or blue. use help locations to get a full list

* @S self

* @E the person who executed the command

* @M master

* Raw coordinates (number,number,number)


***
For convenience, raw coordinates can be defined as simply as `0,10,0` however they must be surrounded by parentheses if you want to include a negative sign, like so `(0,0,-10)`

***

note that in the case of defining a vector, @s is referring to each person who is receiving the command individually. That means if you use the command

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