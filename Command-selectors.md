Command selectors can be used to add extra properties to a command

# `[local]`

Will cause the command to only execute locally to the person who sent the command. This selector causes the command to not even be sent over the network, which is especially useful in cases where you don't want to clutter the network with unnecessary traffic.

example: `[local]tp @a red` will only teleport the person who executed the command, despite targeting @a.


# `[overflow]`

Will cause the command to be treated as a single command even if it includes a semicolon `;`