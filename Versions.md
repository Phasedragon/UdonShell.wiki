### Upcoming unreleased version

* [Replacement tags for command aliases](https://github.com/Phasedragon/UdonShell/wiki/Aliases#replacement-tags) 

* Added Profiles, which are text files that contain information about how a player should be treated.

* Added Command trigger and command interactable, which are scripts that provide a dropdown-based way to attach commands to objects. These can be triggered by events such as onplayerentertrigger, interact, and more. 

* Removed ban list and op list, replaced with profiles

* Set and send commands have changed to include the name of the udonbehaviour you are affecting. For example `send noclip.enable`

* Added Ping command which allows you to ping specific players and get a response back from them so that you know everything is functional

* Fixed bug where noclip flying tried to maintain Y position even after a teleport

* History lookup with ctrl-R in terminal and dedicated history button in GUI

* Noclip can be toggled by double tapping jump

* Improved editor interface for external udon references

* Added whisper and broadcast

* Added category tabs to GUI

* Added acceleration and hoverdistance to noclip

* Changed name sanitization. It no longer converts everything to question marks, it now converts special characters to a number surrounded by single quotes. For example a space is '32'

* When defining players in the editor, you can now safely include sanitized names because sanitization preserves all information

### V0.7.1 August 26th

* Fixed various null reference crashes

* Changed default physgun key to shift G to avoid conflict with av3.0 menu

* Added oppedcommands, which will activate whenever someone receives op

* Added highestopcommands, which will activate for whoever is at the highest position on the op list in the instance


### V0.7 August 25th

* Implemented UdonToolkit to have a fancy inspector and to allow for prefab differences

* Fixed name recognition and targetting. Names are now sanitized to alphanumeric (0-9 and a-z). All characters outside this range are converted to '?'

* Fixed prop despawning

* Added more special math options - velocity, head, clamp, clampmagnitude

* Improved space modifiers (~ and #) to be more generic

* Changed ban to jail to be more self explanatory

### V0.6.2 August 6th

* Added position/rotation arguments to whisper and broadcast

* Added null check in case teleportlocations were null

* Added [FX Function](https://github.com/Phasedragon/VTools/wiki/FX-Function) which allows you to create particle/audio effects and activate them at any location and pointing in any direction

* Improved handling of player names that contain special characters like spaces, +, -, &

* VR Panel now reparents to the player's root when detached

### V0.6.1 August 4th

* Added audio to VR panel buttons

* Fixed some incompatibilities that made the vr panel break in open beta

* Fixed broadcast command

* Fixed bugs that broke proplibrary

* VR Panel now resizes to your avatar

* If you leave op list blank, it will now just op everyone

### V0.6 August 3rd

* special character ^ has been changed, it no longer represents a space modifier like `@e^0,0,1`, instead it is used for power like `5^2 = 25`. The ~ character has taken it's place, so `tp @e~0,0,5` would teleport you 5 meters forward. ~ was previously used to add two vectors together, and was redundant since you can just add them together directly with `@e+0,5,0`

* added autocomplete to make suggestion. this works for functions and base-level arguments but does not yet help when defining more complex functions

* added a vr interface, which can be used by reaching up to your left shoulder

* improved visuals across the board, including a fancy blur shader thanks to Xiexe

* added command triggers, which are sort of like an alternative to vrc triggers. You can make them send commands when someone interacts, onentertrigger, onpickupusedown, etc.

* improved math parsing, so you can choose which order the given math is evaluated. 

For example ```5*5+5 = 30``` but ```5*(5+5) = 125```

* added a few variables that can be accessed in math parsing such as numplayers, indexofplayer, timesincelevelload, random, normalize, raycast, and spherecast.
for example: ```numplayers/indexofplayer``` will give you a value between 0 and 1 of where the player is within the list of players. This is used in the meetingonme command, which will line up every player in the instance in an evenly spaced circle. (Documentation needed)

* added broadcast and whisper commands, to talk to everyone in the instance at once or just a specific group of people.

* added prop library functionality, so you can spawn basic pickups. You can add new props in the proplibrary/templates gameobject. Anything you put in there will be a template, and you can spawn as many of them as you want. The proplibrary can have a maximum of 128 objects out at once, and each object can transform into a template.