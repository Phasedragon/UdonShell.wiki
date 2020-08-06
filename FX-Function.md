The FX function allows you to launch particles and audio clips at a specific location/rotation. To add a new effect, simply drop a particle system or audio source into the FXParent object.

***

All particles and audio sources should be set to play on wake false and looping false

***

Particle systems simulation space should be set to world because the object gets moved around to the most recent location

***

Only audiosources on the root object (direct child of FXParent) will be activated. Only one particle system at the root will be activated as well, but due to the nature of particles any children will inherit the state. Thus if you want both audio and particles, you must put both on the same object.

***

The name of the object should be unique so that you can properly choose what effect you want.