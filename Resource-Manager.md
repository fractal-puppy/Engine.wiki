The main use of the resource manager is to have a list of all the assets inside the engine, this list is useful for:
* **Keeping a record of the times a resource is used:** if an asset is needed by more than one Game Object it can be shared on memory instead of using a copy. If a texture is used 100 times we only load it once, which saves up a lot of memory. Also once it isn't used by any Game Object it is deleted from memory.
* **Use our own file formats:** textures, model, etc. files can be too big or have useless data for the engine, that's why each asset gets imported from "Assets" to "Library" with the useful data.

# Resource Manager Panel
To help to debug a Resource Manager Panel has been included inside the "Tools" menu. On this panel, you can take a look at every resource listed inside the engine and its information.

![](https://i.imgur.com/XiFoZoo.png)

* **UID:** This parameter is the identification number, it is unique for each resource. 
* **Name:** The name for the resource, it will take the name of the file located in assets.
* **File:** The path, name and extension of the original file located in Assets.
* **Exported File:** The path, name and extension of the imported file.
* **References:** Number of times this resource is being used on the scene. If it is bigger than 0 it means it is loaded in memory.
* **Type:** The type of resource it is (Texture, Mesh, Animation...)

* You can take a look at the variables specific for the resource type by clicking on the **"View" button**.
* You can modify all resource variables by clicking on the **"Edit" button**.

## Shorting

![](https://i.imgur.com/eAcokpR.gif)

You can use the titles of each variable to short the list. If you click on one the list will get shorted using that variable as reference (first click ascending, second descending).

## Warnings!!!
* Once a UID has been assigned it will be saved inside a .meta file next to the asset and it will get imported with that UID even if you delete the imported file from Library. But, if you delete the .meta file the engine will lose track of this resource and give it a new UID. This means that every reference to this resource (ex: saved scenes) will be lost.
* The Resource Manager Panel is for debugging only, while it is open the engine performance is decreased.
* If you modify the variables by using the "Edit" button, errors might be triggered, it is designed for debugging so be careful. 