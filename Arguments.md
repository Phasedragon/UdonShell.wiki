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

* [Vector](https://github.com/Phasedragon/VTools/wiki/Vectors)

Used to define a position or direction. Made up of multiple numbers.

* [Number](https://github.com/Phasedragon/VTools/wiki/Numbers)

Used to define floats, ints, and combined together to make a vector.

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