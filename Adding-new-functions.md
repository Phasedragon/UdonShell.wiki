There are two ways to add new functions to UdonShell.

## Use Send and Set functions

The first and easiest option is to simply plug an udonsharpbehaviour into the "Udon Targets" array which is in the external references tab of the UdonShell Core. The editor script will automatically find and store all public events and variables on the udonbehaviours that you give it. Then you can use the send and set commands to interact with those udonbehaviours


## Adding custom functions

If you want to create your own functions from scratch, you'll have to dig into the core script. There is no automatic generation of anything, so some things have been laid out in a way that makes it easy to edit by hand. I will go through the process that I do when adding a new function.

Find the "FunctionLibrary" function and scroll all the way to the bottom

![rider64_9uI8oMz2I5](https://user-images.githubusercontent.com/24859894/131299649-f68f339b-ff92-435e-807c-55bed844e83a.png)

Duplicate the existing format and increment the number by one. Then give your new function a name. **Do not forget to increase the size of the `FunctionDefinitions` and `FunctionCategories` arrays below as well.** If you don't do that everything will break. Then you can add whatever code you want inside `case 2:`

![rider64_BSf3i90Qbu](https://user-images.githubusercontent.com/24859894/131300470-2e6f5f59-adee-4ac4-a521-36bd060d9e8f.png)


## Configuring the arguments of custom functions

If you want to add arguments to your new function, modify the string that is being set in the `FunctionDefinitions` array. Line 5546 in the above images. This is how you define the format of the function's arguments, so by saying `newfunction type:target` that means your function accepts one argument and that argument is a `target`. 

**If you add a `target` argument to your function, then by default the function will only execute for the players that are targetted.** If you want the code to execute for all players, simply add `/always` to the argument format, so it would be `newfunction type:target/always`

If you want to present a custom name to an argument that will be displayed when using autocomplete, add `/name:customname` to the argument format. So `type:string/name:wow` means that the autocomplete would ask for a string named `wow`

If you want to make some arguments optional, you can add a combination of `lessthan` and `default` to the argument format. `type:target/lessthan:2/default:@s` means that if the user sends a command with less than 2 words (this includes the function itself) then it will use `@s` instead.

If you want the user to input strings with spaces, you can add `/overflow` to the argument format. This makes it possible to do a command like `message @a wow this is a complete sentence!`. However, be aware that overflow can only be added to the last argument in the command.

## Types of arguments

You can find the list of all argument types in the `SetupFunctions` function. These have a rough organization that means if they are below 100, they are some kind of type that gets parsed like a vector, number, player, etc. All arguments above 100 are just strings with specific autocomplete rules.

![rider64_8RJOewNwpH](https://user-images.githubusercontent.com/24859894/131302436-b4631e6e-1491-4c7c-bc44-5704ba31b46b.png)

## Adding autocomplete logic to custom arguments

The `GetAllSuggestions` function handles how each argument type gathers the different possibilities for the autocomplete, and the numbers here match the list of arguments above. Modifying this is very much for advanced users, but the basic concept is that this gives you the opportunity to plug a string array into the `GetSuggestions` function. That array can come from anywhere, it can be dynamically generated, whatever you want to do.

![rider64_FrPDRgCrcr](https://user-images.githubusercontent.com/24859894/131304455-4daafae9-7629-44e3-a790-ee96bc8b60a7.png)