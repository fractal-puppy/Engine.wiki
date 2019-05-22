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