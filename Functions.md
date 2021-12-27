This is a list of some available functions. 

Capitalization does not matter. 

Text surrounded by parentheses indicate the type of argument required by the function. Some functions offer alternative sets of arguments, also known as overloads. For example if you execute the tp function with two arguments, it will interpret the first argument as a target and the second argument as a vector. But if you execute it with one argument, it will interpret that as a vector and the target will be the person executing the command.

Commands can be preceded by [command selectors](https://github.com/Phasedragon/UdonShell/wiki/Command-selectors) in order to choose who you want to send the command to.

* tp ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets)) ([position](https://github.com/Phasedragon/UdonShell/wiki/Vectors)) (rotation)

* velocity ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets)) ([vector](https://github.com/Phasedragon/UdonShell/wiki/Vectors))

* respawn ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* listplayers

* printplayers

* undo ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* runspeed ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets)) ([number](https://github.com/Phasedragon/UdonShell/wiki/Numbers))

* jumpimpulse ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets)) ([number](https://github.com/Phasedragon/UdonShell/wiki/Numbers))

* gravity ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets)) ([number](https://github.com/Phasedragon/UdonShell/wiki/Numbers))

* roll ([dice](https://github.com/Phasedragon/UdonShell/wiki/Arguments))

* [send (target) (command)](https://github.com/Phasedragon/UdonShell/wiki/Set-and-Send)

* [send (command)](https://github.com/Phasedragon/UdonShell/wiki/Set-and-Send)

* [set (target) (variable) (value)](https://github.com/Phasedragon/UdonShell/wiki/Set-and-Send)

* [set (variable) (value)](https://github.com/Phasedragon/UdonShell/wiki/Set-and-Send)

* logcolor ([color](](https://github.com/Phasedragon/UdonShell/wiki/Arguments)))

* paralyze ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* unparalyze ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* ban ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* unban ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* avatar ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets)) ([avatarID](](https://github.com/Phasedragon/UdonShell/wiki/Arguments)))

* [setalias](https://github.com/Phasedragon/UdonShell/wiki/Aliases) (aliastype) (aliasname) (aliascontents)

* [focus](https://github.com/Phasedragon/UdonShell/wiki/Focus) ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* broadcast

* whisper ([target](https://github.com/Phasedragon/UdonShell/wiki/Targets))

* [FX](https://github.com/Phasedragon/UdonShell/wiki/FX-Function) (EffectID) (Position) (Rotation)


If you want to add your own functions, see documentation [here](https://github.com/Phasedragon/UdonShell/wiki/Adding-new-functions)