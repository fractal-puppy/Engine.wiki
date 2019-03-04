The **transform component** is the one in charge to set up a gameObject into the world. It is made out of three vectors:

<div align="center"><img src="https://i.imgur.com/OywOTMr.png"></div>

----
### Position
This vector gives the 3D **local coordinates** of the gameObject. By local we mean that it is referenced by his parent gameObject. If a gameObject´s parent is the **World**, then his position will be **World coordinates**, but if you gameObjects has another gameObject as a parent, then it´s position´s point of reference will be the gameObject.

**_Example_:**

_A gameObject **"A"** doesnt have parent, and it´s position is (3, 0, 0). GameObject **"B"** has **"A"** as it´s parent. The position of **"B"** is (1, 0, 0). This means that the world position of gameObject **"B"** is (4, 0, 0)_

----
### Rotation
This vector is in charge to orient the gameObject into the world. It is measured in degrees (not radians) and as it happens with the position, its also a **local** measure, this means that it´s referenced by it´s parent (or World)

----
### Scale
This vector handles the size of a gameObject, it can be scaled in any of the 3 axis. And surprise surprise, it is a local measure. So beware of the parent reference.

----
### That´s all for the Transform Component!

# ❤️