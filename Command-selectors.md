Command selectors can be used to choose exactly who executes a command

* `[local]`

Will cause the command to only execute locally to the person who sent the command. This selector causes the command to not even be sent over the network, which is especially useful in cases where you don't want to clutter the network with unnecessary traffic.

example: `[local]tp @a red` will only teleport the person who executed the command, despite targeting @a.


More command selectors coming eventually