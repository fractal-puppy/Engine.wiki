# Scripting
This is a first version of the scripting feature, follow these steps for setup:

1. Update VS to last version (>= 15.9.5).
3. Compile the Engine.
4. Compile Scripts (BaseScript is already compiled by the Engine). 😄 
5. To create your custom script, first include [TemplateScript.zip](https://drive.google.com/open?id=1EhBbMKBZhVYa5VmZ1nmgFIx8zevnnHMb) inside Documents/Visual Studio 2017/Templates/ProjectTemplates.
6. Then follow this [Tutorial](https://drive.google.com/open?id=1zUJc-IFYMmCiGMncUAb54r1TrgaChWkG).
7. Remember to always compile scripts with the same configuration as the Engine.
8. When you modify a script you need to compile it -> Ctrl + Shift + B.
9. 😃

To call functions of a script (A) from another (B):

First, make sure that the #include to that script can be performed: 
Go to the script project properties -> C++ -> Additional include directories and add the path to the script.

Now, to make the call:
1. Right click on the project of the script (B) -> Add -> Reference
2. Select the script (A)

# HotReloading
## What is this?
 A way of editing scripts while the Engine is running that speed ups the gameplay programming.
## Okey but what do I have to do?
You have to open the Engine not with Visual Studio but instead you have to use the generated EXE.
1. Compile engine+scripts
2. Open the folder where the EXE has been created (for instance if you choose Release, it's under Engine/Release)
3. Copy this in to the Game/ folder
4. Launch the Engine from there
5. Edit scripts in visual studio and compile them whenever you want. (One script compiled at a time is supported).
6. Once it is compiled it will be applied while the Engine is running, depens on compiling times (usually less 0.5 seconds or less).

## Does it work well?
- **Engine Running**: If you are not in Play mode it is guaranteed that changes will be applied correctly.
- **Engine Playing**: If you are playing it depens on the script. For small and isolated scripts it will work for most cases. For huge and important scripts it will probably work too but it can create some small bugs.
- **Game Build**: It is disabled for GameBuild and GameBuild Debug. It could be enabled in the future if we needed to.
## What to do to enable it?
- In Configuration on the Engine there is a tab for scripts where you can toggle the hot reloading. It is enabled by default.

## Nice, how does it really work?
When you compile a script while the engine is running I create a copy of the script with the _.hot_ extension. Then the Engine detects it and unloads the given script, if it can, serializing the information of the script and the gameobject associated. In case the script could'nt be serialized because of dependencies, it unloads all the scripts and reloads all of them afterwards with the new compiled script.
