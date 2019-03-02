**The Hierarchy Panel** is where all the gameObjects of the scene are displayed as a list. From here you can set dependency between gameObjects, create new ones, duplicate and delete them.

<div align="center"><img src="https://i.imgur.com/aa9ERRJ.jpg"></div>

----
### GameObjects dependencies

A gameObject can be parent or child of another gameObject. This means that the child will always depend on the parent. If you transform a parent, it will also affect the child, but not on the other way.

When a gameObject is child of another gameObject, it will be shown a bit **righter** than his father. In the example below, you can see that **_Body_** and **_Eyes_** are childs of **_ZomBunny_**. You can also press in the **arrow** to hidden the childs of a gameObject.

<div align="center"><img src="https://i.imgur.com/SudLzkP.jpg"></div>

You can **drag & drop** a gameObject to set it as a child of another gameObject. If you want to set it as a parent, you need to drag it to **World**

### World

World is the **main gameObject** of the scene. It is the parent of all the others gameObjects created. It cannot be **duplicated nor deleted**

### Hierarchy submenu