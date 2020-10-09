A target is an [argument](https://github.com/Phasedragon/UdonShell/wiki/Arguments) used to define who a command is targetting. This can be either a specific player or a group of players.

* Any player name, not case sensitive, can be partial

* `@A` all players in the instance

* `@S` self

* `@E` the person who executed the command

* `@M` master

* `@L` late joiners

* `@O` all ops

* `@F` [focused players](https://github.com/Phasedragon/UdonShell/wiki/Focus)

* [Target Selectors](https://github.com/Phasedragon/UdonShell/wiki/Target-Selectors)


***

Multiple targets can be added or subtracted together in order to fine tune exactly who you want to target.

`@a-@e` selects everyone in the instance except the player executing the command

`@m+@e` selects the master and the player executing the command

***

If you want to target people only if they belong to multiple specific groups, you can use `&`

`@o&[distance:@e:5]` selects ops that are also within 5 meters


***
In the case of defining a target, @s refers to the person executing the command. Unlike when defining a [vector](https://github.com/Phasedragon/UdonShell/wiki/Vectors) it is functionally identical to @e when defining a target.

`tp @s red` will teleport you to the red location

`tp @e red` will also teleport you to the red location