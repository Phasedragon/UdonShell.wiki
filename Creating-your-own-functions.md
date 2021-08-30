There are two ways to add new functions to UdonShell.


***

The first and easiest option is to simply plug an udonsharpbehaviour into the "Udon Targets" array which is in the external references tab of the UdonShell Core. The editor script will automatically find and store all public events and variables on the udonbehaviours that you give it. Then you can use the send and set commands to interact with those udonbehaviours


***

If you want to create your own functions from scratch, you'll have to dig into the core script. There is no automatic generation of anything, so some things have been laid out in a way that makes it easy to edit by hand. I will go through the process that I do when adding a new function.

1. Find the "FunctionLibrary" function and scroll all the way to the bottom

![rider64_9uI8oMz2I5](https://user-images.githubusercontent.com/24859894/131299649-f68f339b-ff92-435e-807c-55bed844e83a.png)
