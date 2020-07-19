## Complex arguments that require their own page

* [Targets](https://github.com/Phasedragon/VTools/wiki/Targets)

Used to define a player or groups of players

* [Vectors](https://github.com/Phasedragon/VTools/wiki/Vectors)

Used to define a position or direction. Made up of multiple numbers.

* [Numbers](https://github.com/Phasedragon/VTools/wiki/Numbers)

Used to define floats, ints, and combined together to make a vector.



## Uncommon or simple arguments that do not have their own pages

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

The first number determines the red component

The second number determines the green component

The third number determines the blue component

The fourth number determines the alpha component

Example: `logcolor 1,0,0,1` will turn the log red.