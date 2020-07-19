Focus is a function used to specify a player or group of players and remember them for later use.

Once you have chosen your focus, you can recall them by using the @f shortcut in any [target](https://github.com/Phasedragon/VTools/wiki/Targets) argument.

example: `focus [distance:@e:10]` will focus all players within 10 meters radius of yourself

`tp @f red` will teleport all focused players to the red location. Great for tour groups!


***
This function is entirely client side, which means if you focus based on distance or some other target that depends on position, it will be determined on your own client and you don't need to worry if someone had already left the area by the time they receive your command. It is effectively favor the shooter.

***
Known bug: Because it functions by keeping track of the index of each focused player, it can become inaccurate if someone leaves the instance.