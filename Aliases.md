Aliases allow you to create quick shortcuts for the following features:

* command
* avatar
* vector
* target

***

Aliases can be defined in two ways, either through the editor or ingame. Note that if an alias is defined ingame, it will only work for people who were in the instance when the alias was declared.

***

Aliases set in editor can be a way of getting around the vrchat string syncing limit. Normally you can only have commands that are a few dozen characters long. But if you use an alias set through the editor, it can be nearly as long as you want.

***

`setalias (type) (aliasname) (aliascontents)`

* type refers to the type of alias you want to set, as seen above

* aliasname refers to the name of the alias that you want to call after it has been set.

* aliascontents can be whatever you want the alias to link to


***

example: `setalias target stooges moe+larry+curly`

then if you execute `tp stooges red` it will teleport moe, larry, and curly to the red location

example: `setalias avatar brush avtr_44c0a091-8a98-4467-af04-a2f6110391ae`

then if you execute `avatar @a brush` everyone will turn into the brush avatar

example: `setalias vector random (r-10:10,0,r-10:10)`

then if you execute `tp @a random` everyone will teleport to a random position within a 20x20 meter square

example: `setalias command repel velocity [distance:@s:5]-@s @l-@s*5+0,5,0`

then if you execute `repel` it will push away all players within 5 meters of you

***

Aliases cannot contain other aliases. `setalias command jump velocity stooges 0,5,0` would not work because it contains the stooges alias.

### Replacement tags

Command aliases can contain replacement tags. Replacement tags are a dollar sign followed by a number `$1 $2 $3`. They allow you to create aliases with arguments.

Example: `setalias command print foo$1`

then if you call the function `foo bar`, the `$1` will be replaced with `bar`. You can have multiple occurrences of the same replacement tag and you can have multiple different replacement tags.

Example: `setalias command add3 print $1+$2+$3+$1`

This alias has 3 different replacement tags, so it must be called with 3 arguments. `add3 5 7 4` will unpack into `print 5+7+4+5`