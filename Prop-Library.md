The prop library is a system that allows you to spawn up to 128 pickups from a pool. Each of these pickups can transform into a number of templates. For example you could make a sword template and then you can spawn up to 128 swords.


## Direct child name keywords:
A prop will look for special keywords in the names of it's direct children

### Animator
If an object of this name is a direct child of the template, then it will

### Grip
If an object is a direct child of the template and it is named "Grip" then it will be slotted into the pickup's grip slot and the pickup will be set to "Grip" orientation mode

### Gun
If an object is a direct child of the template and it is named "Gun" then it will be slotted into the pickup's grip slot and the pickup will be set to "Gun" orientation mode.


## Children of Animator keywords
A prop will look for special keywords in the names of it's animator's children. This allows for the animator to communicate with the prop in order to enable special behavior.

### Despawn
If an object is a child of the animator and is named "Despawn" then the prop will despawn when this object is enabled.

### Drop
If an object is a child of the animator and is named "Drop" then the prop will be dropped when this object is enabled.


