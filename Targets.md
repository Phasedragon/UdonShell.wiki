A target is an [argument](https://github.com/Phasedragon/UdonShell/wiki/Arguments) used to define who a command is targetting. This can be either a specific player or a group of players.

* Any player name, not case sensitive, can be partial

* `@A` all players in the instance

* `@S` the person who executed the command

* `@M` master

* `@L` local player

* `@O` all ops

* `@F` [focused players](https://github.com/Phasedragon/UdonShell/wiki/Focus)

* [Target Selectors](https://github.com/Phasedragon/UdonShell/wiki/Target-Selectors)


***

Multiple targets can be added or subtracted together in order to fine tune exactly who you want to target.

`@a-@s` selects everyone in the instance except the player executing the command

`@m+@s` selects the master and the player executing the command

***

If you want to target people only if they belong to multiple specific groups, you can use `&`

`@o&[distance:@s:5]` selects ops that are also within 5 meters


***
Note that at one point, the executor of the command was targeted with @e instead of @s. Some documentation may still reflect that. @e is still a valid way of targeting the executor of the command but it does not retain the functionality of referring to the local player. For that you should use @L