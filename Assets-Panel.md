
The Assets window lets you take a look at the content located inside **/Game/Assets/** directory. Let's take a look at what can be found inside this window:

<img src="https://i.imgur.com/KYE1JHt.png">

1. This text tells you the path you are currently looking at.
2. This icon will allow you to go back one directory. If you click on it you will go back one directory on the path.
3. This icon represents a folder. If you click on it the content shown on the panel will be the one located inside that folder. 
4. Those icons are examples of how files are displayed, each file type will have its own icon. The ones showed are .FBX and .png files. Only file extension recognized by the engine will appear on this panel.

## Functionalities
Using the right click inside this window you can access to different functionalities, they will change if the click is done while hovering a folder, asset or the background.

![](https://i.imgur.com/PZoGVXw.png)
### 1. Rename:
You can change the name to folders or files. A pop-up will show once you've selected this option to choose the new name. If the name is not available, because there is already another Asset of the same type with the same name or there is a folder with the same name on that path, a message will show. Once you've selected a new name click on the "Accept" button to rename it.
![](https://i.imgur.com/7mfaaLq.png)

### 2. Delete
It deletes the selected element from its location (not only inside the engine, but it is also deleted from disk), if it is an asset it will delete any trace of it inside the Resource Manager.

### 3. Import Configuration
You can modify the importing configuration (in case it has any options) of an Asset. Once selected, a Pop-up will show up with the import options you can modify, they are specific to each type of asset. Once you click on the "Accept" button the asset will be reimported for engine use.

![](https://i.imgur.com/AefdgIu.png) 

### 4. New Folder
If you click on the background you will be able to create a new folder. Just choose the name for the folder on the pop-up and click on the "Accept" button. The pop-up will warn you if the name of the folder is not available. 

![](https://i.imgur.com/NLGci4c.png)
 
## Warnings!!!
* **Avoid moving, renaming or deleting files from outside of the engine**. The Resource Manager will lose track of the Asset and that can lead to errors inside your scene. To rename or deleting a file always use the option provided by the Assets Panel (moving is still in development).
* **Never add two assets of the same type with the same name**, even if they are on different directories. For example: don't add example.jpg and example.png, even if they have different extensions they can lead to errors inside the engine.