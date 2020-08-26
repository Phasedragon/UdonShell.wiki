This page lists all the different things you may want to do after importing the package.

## Essential Setup

* Add the prefab to your world

The prefab is located in Assets/Phasedragon/Adminutilities/Prefabs

* Select the core udonbehaviour, scroll all the way to the bottom, and click "compile all udonsharp behaviours."

* Click on a toggle or modify any setting in the core's UTController script to guarantee that it will write all the values to the udonbehaviour.

## Essential if you choose to modify any settings on the core

* DO NOT modify any settings on the udonbehaviour directly. Always use the UTController.

* After changing settings, select the root "AdminUtilities" object and apply changes to the prefab. Do not unpack the prefab if you ever want to move on to a new version easily. Yes, the UTController warns about using prefabs. Unpacking is an easy way out, but prevents all upgradeability. As long as you apply changes, you are doing it correctly and you don't need to unpack. If you don't save changes, then all the udonbehaviour properties will revert back to the prefab's settings.

## Optional Setup

* Change op list

Navigate to the settings section of adminutilities/core. There you can find the op list, where you can choose who gets access to the admin controls automatically.

* Change OppedCommands and HighestOpCommands

Anything you put in OppedCommands will automatically execute when someone becomes an op, either through the oplist or through someone giving it to them. Anything put in HighestOpCommands will automatically execute for the person who is at the highest slot in the op list. If the highest op leaves, the list will be re-checked to find who is the next highest. This is necessary for physgun because only one player can have it at a time.

* Set up teleport locations

In the references section of core, you can find the teleportlocations inspector. If you provide transforms with unique names, you will be able to teleport to them

* Add a world root to the noclip script

If you want to be able to fly through the world with noclip, you have to provide a gameobject which will be marked as walkthrough by the noclip script. All children of that gameobject will be changed to the walkthrough layer, and back to the default layer. Be careful not to affect any objects where the layer matters. Note that if you have thousands of objects, this can be quite expensive to do because it has to iterate through every single child. I would recommend providing a root object with only a few hundred children. For example if you have large environment meshes and thousands of prop objects, you could target the environment meshes and leave the prop objects untouched.

* Add templates to the proplibrary

If you want to be able to spawn your own props, you can add templates to the proplibrary. This needs more documentation but in the meantime if you want to use it now just ask me.