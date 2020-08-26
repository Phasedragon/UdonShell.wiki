This page lists all the different things you may want to do after importing the package.

## Essential Setup

* Add the prefab to your world

The prefab is located in Assets/Phasedragon/Adminutilities/Prefabs

* Select any udonbehaviour and click "compile all udonsharp behaviours"

## Optional Setup

* Change op list

Navigate to the settings section of adminutilities/core. There you can find the op list, where you can choose who gets access to the admin controls automatically. The physgun can only be given to one player at a time, so if a name is higher on the op list, they will have a higher priority for getting it.

* Set up teleport locations

In the references section of core, you can find the teleportlocations inspector. If you provide transforms with unique names, you will be able to teleport to them

* Add a world root to the noclip script

If you want to be able to fly through the world with noclip, you have to provide a gameobject which will be marked as walkthrough by the noclip script. All children of that gameobject will be changed to the walkthrough layer, and back to the default layer. Be careful not to affect any objects where the layer matters. Note that if you have thousands of objects, this can be quite expensive to do because it has to iterate through every single child. I would recommend providing a root object with only a few hundred children. For example if you have large environment meshes and thousands of prop objects, you could target the environment meshes and leave the prop objects untouched.

* Add templates to the proplibrary

If you want to be able to spawn your own props, you can add templates to the proplibrary. This needs more documentation but in the meantime if you want to use it now just ask me.

