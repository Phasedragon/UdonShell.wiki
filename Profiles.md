Profiles allow you to hand out permissions to specific people however you want. 

Profiles are assigned in three ways: 

* The default profile which is given to anyone that is unspecified

* The oplist which allows you to define specific people and the profile to give them

* Ingame with the setprofile command

***
There is currently a limitation with profiles and aliases where if someone sends a command with an alias that you don't have, you won't be able to unpack it. This will be resolved later, but until then every profile needs to have every alias


***


These are the following properties currently available in profiles:

* isop:

true/false boolean, controls whether this profile is given permission to open the console

* profilecommands:

A list of commands that will be executed as soon as this profile is loaded by this player. All profile commands will bypass whitelists and prefixes. Adding the [local] prefix to all profile commands is recommended to reduce network traffic when a lot of players are loading in. profile commands include the full capability of the command system, allowing you to change run speed, set noclip, or activate triggers unique to one player.

* highestopcommands:

A list of commands that will be executed if this player is the highest priority op in the instance. Re-checked whenever any players leave. Can be used to give ownership of some special object like the physgun.

* enforcedprefixes:

A list of prefixes that will be forcefully added to the beginning of every command a player with this profile tries to send. [local] can be added here if you want a profile to only ever affect themselves, and not grief other players.

* whitelistenabled:

True/False boolean, controls whether or not a whitelist applies to the functions this profile is allowed to use. If this is true, you will start from zero functions and have to add everything manually.

* functionwhitelist:

A list of functions allowed when whitelist is enabled

* blacklistenabled:

True/False boolean, controls whether or not a blacklist applies to the functions this profile is allowed to use.

* functionblacklist:

A list of functions disallowed when blacklist is enabled

* commandaliases:

A list of command aliases in alias=result format. For example if you added `jump=velocity @s 0,10,0` to this section, then when you entered the jump command it would unpack into `velocity @s 0,10,0` and launch you into the air.

* avataraliases:

* targetaliases:

* vectoraliases:

* coloraliases: