The prop library is a system that allows you to spawn up to 128 pickups from a pool. Each of these pickups can transform into a number of templates. For example you could make a sword template and then you can spawn up to 128 swords.

Some props can also have extra gun logic. In order for a prop to be identified as a gun, it needs to include at least a sourcetransform or a hittransform, but both are not required. If a HitTransform is not included, it will not do any raycasting as it is assumed that you will use a particle system for everything instead.

## Prop parameters
These are parameters that can be added to any prop that will change how it behaves. You can add parameters either when spawning the prop, in the prop params field, or afterwards with the setparams command. The format for parameters is "key":"value","key":"value". For example, "ontrigger":"fx party $pos","scale":"2" will make a prop with double scale and play the party FX when it is clicked. "$pos" and "$rot" are replacement tags available to all commands that will be replaced by the position and rotation of the prop.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| Name | String | A read-only parameter that is added to every prop, displaying the name of the template used.|
| UUID | String | A unique ID for use in identifying props when they are being transferred across maps. If a bot is in the instance, it will automatically define a unique and random UUID for every prop that spawns, for use in our database. You can also manually define UUIDs with a human-readable string so that you can easily find it later, because any command that takes a propid can also accept the UUID. So if you have a special burger, you can give it the UUID "UUID":"specialburger" and then you can later teleport to that burger by doing `tp @s prop:specialburger`|
| scale | Float or Vector3 | Custom scale of the prop. If a single number is provided, that number will be used for all 3 axes. If you want to specify axes individually, you can specify each axis separated by a comma. This is a modifier on top of the normal scale of the template, so 1 is always the normal scale regardless if the template is scaled to something else normally. "scale":"5" will scale the prop to 5 on each axis. "scale":"1,5,1" will scale the prop to 5 on just the y axis.|
| pocketmask | Bitmask | Changes where you're able to attach the prop to your pockets. For example, "pocketmask":"0001" will allow the prop to be attached to your head. |
| iskinematic | Bool | Changes the kinematic state of the prop, which means whether or not it is affected by physics. Enabling this will cause it to float.|
| pickupable | Bool | Changes whether or not the prop is pickupable|
| gravity | Bool | Changes whether or not the prop is affected by gravity. |
| DropOnTP | Bool | Setting this to true will cause the player to drop this prop if they ever get teleported. Good for capture the flag! |
| mass | Float | Changes the mass of the prop. |
| drag | Float | Changes the drag of the prop. |
| angulardrag | Float | Changes the angular drag of the prop. |
| layer | Int | Changes the layer of the prop, which affects what it collides with. By default, all props are on the pickup layer, which is 13. If you want a prop to collide with players, you need to put it on the default layer, which is 0. For example, `"layer":"0"` will allow a prop to collide with players. |
| cooldown | Float | When set, cooldown prevents the prop from sending commands faster than the specified time. |
| text | String | If the prop template has a text component on it, then this parameter will allow you to set that text to whatever you want. |

## Gun Parameters
Gun parameters behave exactly as regular prop parameters, but only affect guns.

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| Damage | float | Changes the amount of damage that this gun does. |
| Type | string | Changes the damage type that this gun does. Must be either `Mundane` or `Magical` |
| Element | string | Changes the damage element that this gun does. |
| ShootDelay | Float | Changes the delay between shots if this is a gun. |
| ChargeTime | Float | Changes how long it takes to charge up the gun before it's able to shoot.|
| Range | Float | Changes how far this gun shoots. |
| RandomAngle | Curve | Changes the random spread angle that this gun shoots at.|
| ReloadDelay | Float | Changes the reload delay if this is a gun. |
| MaxAmmo | Int | Changes the maximum ammo of the gun. |
| BurstCount | Int | Changes the number of shots fired per trigger pull if this is a gun. |
| BurstDelay | Float | Changes the delay between each shot within a burst if this is a gun. |
| AutoFire | Bool | Changes whether or not the gun fires fully automatically. |
| RequireTwoHands | Bool | Changes whether or not this gun requires two hands to shoot. |
| RequireMagicUser | Bool | Changes whether or not this gun requires magic to shoot. |


## Command parameters

Command parameters allow you to make the prop send commands, vastly expanding their capability. Commands can affect other props, they can affect the prop that is sending the command, they can spawn new props, or they can do something completely different.

In all these cases, the command's executor (or, the person referenced by `@s`) is the person who currently owns the prop. This is either the person who is currently holding it, the person who last held it, or if that person has left, then it will be owned by the master. 

**Important:** If you want a prop to send a single command with multiple functions inside of it separated by a semicolon (;) then when you are spawning the prop you need to surround the prop's parameters with {brackets} like so: `spawnpropatplayer @s burger {"ontrigger":"tp @a @s;fx party @s"}`

| Parameter | Type | Description |
| ----------- | ----------- | ----------- |
| ontrigger | Command | A command that will be sent when the trigger is pressed. |
| onhit | Command | A command that will be sent if the prop is a gun and the gun hits a surface. This command has the `$hit` replacement tag, which means if you add that to the command it will be replaced by the location where the gun's projectile hit. For example, `"onhit":"fx party $hit"` will play the party FX at the point of impact.|
| onplayershot | Command | A command that will be sent when a player is shot by a gun. This command has the `$player` replacement tag, which means if you add that to the command it will be replaced by the player who was shot. For example, `"onplayershot":"velocity $player 0,5,0"` will launch anybody who gets shot by it up at 5 meters per second.|
| onplayerheadshot | Command | A command that will be sent when a player is shot by a gun in the head. This command has the `$player` replacement tag, which means if you add that to the command it will be replaced by the player who was shot. For example, `"onplayershot":"velocity $player 0,5,0"` will launch anybody who gets shot by it up at 5 meters per second.|
| onplayerbodyshot | Command | A command that will be sent when a player is shot by a gun in the body. This command has the `$player` replacement tag, which means if you add that to the command it will be replaced by the player who was shot.|
| onplayerlegshot | Command | A command that will be sent when a player is shot by a gun in the legs. This command has the `$player` replacement tag, which means if you add that to the command it will be replaced by the player who was shot.|
| onplayertriggerenter | Command | A command that will be sent when a player touches this prop. This command has the `$player` replacement tag, which means if you add that to the command it will be replaced by the player who touched it. Note that by default, props do not collide with players because they are on the pickup layer. You must also add "layer":"0" to put the prop on the default layer, which makes it collide with players and trigger this event. For example, `"layer":"0","onplayertriggerenter":"tp $player spawn"` will teleport the player to spawn. |

# Prop command replacement tags

Some prop command parameters have their own unique replacement tags, but all of them have a set of generic tags. When sending a command from a prop, you can always use any of these no matter what event triggered it.

| Replacement tag | Type | Description |
| ----------- | ----------- | ----------- |
| $pos | Vector3 | The position of the prop. `"ontrigger":"fx party $pos"` will make a party happen at this prop's location. |
| $rot | Vector3 | The rotation of the prop, as euler angles. `"ontrigger":"fx party $pos 1 1 $rot"` will make a party happen at this prop and the rotation will match it as well. |
| $forward | Vector3 | The forward axis of the prop. Can be used similarly to $rot but with different use cases. `"ontrigger":"velocity @s $forward"` will launch the player in the direction that the prop is facing on the Z axis. |
| $propindex | Int | This is the index of the prop within the prop library. You can use this in commands to refer back to the same prop. For example, `"ontrigger":"removeprop $propindex"` will make this prop remove itself when it has been clicked |
| name | Command | description | 

# Setting up templates

## Direct child name keywords
A prop will look for special keywords in the names of it's direct children.

### Animator
If an object of this name is a direct child of the template, then it will write special parameters to this animator. See the animator section for more details.

### Grip
If an object is a direct child of the prop and it is named "Grip" then it will be slotted into the pickup's grip slot and the pickup will be set to "Grip" orientation mode.

### Gun
If an object is a direct child of the prop and it is named "Gun" then it will be slotted into the pickup's grip slot and the pickup will be set to "Gun" orientation mode.

### SourceTransform
If an object is a direct child of the prop and it is named "SourceTransform" then it will look in the children of that object for a particle system named "SourceParticle" and audiosources named "ShootAudio" and "EmptyShootAudio". Those particle systems and audio sources will be played whenever the gun is shot.

### HitTransform
If an object is a direct child of the prop and it is named "HitTransform" then it will look in the children of that object for a particle system named "HitParticle", audiosources named "BodyHitAudio" and "GroundHitAudio", and a line renderer named "LineRenderer". Those particle systems and audio sources will be played whenever the gun is shot. The HitTransform and The line renderer will be placed in the appropriate location and it's color will be interpolated to transparent.


## Children of Animator keywords
A prop will look for special keywords in the names of it's animator's children. This allows for the animator to communicate with the prop in order to enable special behavior.

### Despawn
If an object is a child of the animator and is named "Despawn" then the prop will despawn when this object is enabled.

### Drop
If an object is a child of the animator and is named "Drop" then the prop will be dropped when this object is enabled.

## Writing to animator parameters
When an animator is added to a prop, the prop will write to these parameters when things happen.

### Trigger
A trigger parameter that will be triggered whenever the owner presses the trigger while holding the prop

### IsLocal
A bool parameter that will be true for only the owner and only while it is being held

### Toggle
A bool parameter that will be toggled whenever the owner presses the trigger while holding the prop. This is backed by a synced bool.

### UseDown
A bool parameter that will be true while the owner is holding the trigger down.

### Held
A bool parameter that will be true while the pickup is being held.

### Ammo
A float parameter that ranges from 0 to 1 that shows how much ammo the weapon has left.

### Shoot
A trigger parameter that will be triggered when the gun is fired.

### Reload
A trigger parameter that will be triggered when the gun is reloaded.

### ReloadSpeed
A float parameter that can be used to modify the speed of the reload animation.


## Reading from animator parameters
Some values are read from the animator to define properties

### shootdelay
A float parameter that defines the minimum time between shooting. If this property is not included, the default is 1. If the gun also has burst properties, this defines the time between the end of one burst and the beginning of another.

### reloaddelay
A float parameter that defines the time it takes to reload. If this property is not included, the default is 2.

### maxammo
A float parameter that defines the max ammo of the gun. If this property is not included, the default is 6.

### randomangle
A float parameter that defines the randomized angle of the gunshot. If this property is not included, the gun will be perfectly accurate.

### audiooneshot
A bool parameter that tells the gun to use the PlayOneshot() function instead of normal Play(). This is slightly more intensive, but worth it if you need multiple instances of the sound to overlap instead of clip.

### burstcount
An integer parameter that defines the number of shots per burst of the gun. If this property is not included, the gun will not shoot in bursts.

### burstdelay
A float parameter that defines the time between the shots within the burst. If this property is not included, the gun will not shoot in bursts.

### autofire
A bool parameter that defines if a gun will automatically shoot the next round if the trigger is still held down. If this property is not included, the gun will be semi-automatic.