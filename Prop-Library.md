The prop library is a system that allows you to spawn up to 128 pickups from a pool. Each of these pickups can transform into a number of templates. For example you could make a sword template and then you can spawn up to 128 swords.

Some props can also have extra gun logic. In order for a prop to be identified as a gun, it needs to include at least a sourcetransform or a hittransform, but both are not required. If a HitTransform is not included, it will not do any raycasting as it is assumed that you will use a particle system for everything instead.

## Prop parameters
These are parameters that can be added to any prop that will change how it behaves. You can add parameters either when spawning the prop, in the prop params field, or afterwards with the setparams command. The format for parameters is "key":"value","key":"value". For example, "ontrigger":"fx party $pos","scale":"2" will make a prop with double scale and play the party FX when it is clicked. "$pos" and "$rot" are replacement tags available to all commands that will be replaced by the position and rotation of the prop.

### Name
A read-only parameter that is added to every prop, displaying the name of the template used.

### UUID
A unique ID for use in identifying props when they are being transferred across maps.

### scale
Custom scale of the prop. If a single number is provided, that number will be used for all 3 axes. If you want to specify axes individually, you can specify each axis separated by a comma. This is a modifier on top of the normal scale of the template, so 1 is always the normal scale regardless if the template is scaled to something else normally.

Usage: "scale":"5" will scale the prop to 5 on each axis. "scale":"1,5,1" will scale the prop to 5 on just the y axis.

### pocketmask
Changes the pocketmask of the prop.

Usage: "pocketmask":"0001" will allow the prop to be attached to your head.

### iskinematic
Changes the kinematic state of the prop.

Usage: "iskinematic":"true" will make a prop kinematic when it normally wouldn't be

### pickupable
Changes whether or not the prop is pickupable. Enabling propdebugger will allow you to bypass this and grab all props.

Usage: "pickupable":"false" will make it so a prop can't be picked up

### gravity
Changes the gravity state of the prop.
Usage: "gravity":"0.5" will make the prop have half gravity

### mass
Changes the mass of the prop.

### drag
Changes the drag of the prop.

### angulardrag
Changes the angular drag of the prop.

### shootdelay
Changes the shoot delay of the gun.

### reloaddelay
Changes the reload delay of the gun.

### maxammo
Changes the max ammo of the gun.

### audiooneshot
A bool parameter that tells the gun to use the PlayOneshot() function instead of normal Play(). This is slightly more intensive, but worth it if you need multiple instances of the sound to overlap instead of clip.

Usage: "audiooneshot":"true"

### burstcount
Changes the burstcount of the gun.

### burstdelay
Changes the burstdelay of the gun.

### autofire
Allows the gun to shoot fully automatic.

### ontrigger
A command that will be sent by the owner when the trigger is pressed.

Usage: "ontrigger":"fx party $pos" will play the party FX at the prop's position

### onhit
A command that will be sent by the owner if the prop is a gun and the gun hits a surface. 
If you add "$hit" to the command it will be replaced by the position of the gun impact.

Usage: "onhit":"fx party $hit" will play the party FX at the point of impact

### onplayershot
A command that will be sent when a player is shot by a gun. You can use $player to identify the player who has been shot. The command executor is the person holding the gun

Usage: "onplayershot":"velocity $player 0,5,0" will launch anybody who gets shot by it up at 5 meters per second.

# Prop command replacement tags

When you give a command to a prop, you can use replacement tags to inject some information into the command.

## $pos

The position of the prop. `"ontrigger":"fx party $pos"` will make a party happen at this prop.

## $rot

The rotation of the prop, as euler angles. `"ontrigger":"fx party $pos 1 1 $rot"` will make a party happen at this prop and the rotation will match it as well.

## $propindex

This is the index of the prop within the prop library. You can use this in commands to refer back to the same prop. For example, `"ontrigger":"removeprop $propindex"` will make this prop remove itself when it has been clicked

## $forward

The forward axis of the prop. Can be used similarly to $rot but with different use cases. `"ontrigger":"velocity @s $forward"` will launch the player in the direction that the prop is facing.

## $hit

If this prop is a gun, then $hit can be used in any gun-related trigger. This is the position that the hit landed. `"onhit":"fx party $hit"` will make a party at the location that the gun has been shot.

## $player

This is used in any trigger that involved a player. OnPlayerShot and OnPlayerTriggerEnter are some examples. "onplayertriggerenter":"message @a $player has touched the prop!"` will make a message appear on everyone's screen that says the player's name. This name is sanitized, so any special characters will be replaced. _ will be replaced with '95'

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