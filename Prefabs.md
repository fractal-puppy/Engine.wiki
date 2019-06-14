# Prefabs

- A prefab is a template of a gameobject. All the properties are copied except for the transform component.

- You can create a new prefab by selecting a GameObject and then in the inspector mark *isPrefab*.

![prefab](https://user-images.githubusercontent.com/25633904/58801461-eddd2980-860a-11e9-92e8-72f8d716bc3f.gif)

- As you can see, another checkbox will appear, *Sync to prefab*. This allows this prefab to be updated whenever the prefab is updated, by default it is already checked on.

- We can also see an *Update Prefab* button. This allows to update a given prefab. This will cause that all prefab instances with *Sync to prefab* checked on, will be updated.

![prefab2](https://user-images.githubusercontent.com/25633904/58801829-eec28b00-860b-11e9-902f-5098cdb660b8.gif)

- When a Prefab is created, it is saved by default in the Assets folder, "Prefabs". In case it doesn't exists, it is created in the Assets base directory.
<img src="https://user-images.githubusercontent.com/25633904/58802073-84f6b100-860c-11e9-9ea4-16018fa618a5.png" width="48">

- In the Hierarchy a GameObject marked as prefab is colored in blue. We still can see the difference in color when this prefab is active or not.

- Prefab instances can be duplicated, deleted as any other gameobject. However nested prefabs are not allowed, so you cannot drag and drop prefab instances inside other prefabs.

![prefab3](https://user-images.githubusercontent.com/25633904/58836522-4fc48000-8659-11e9-95c6-55ba07e0b293.gif)

- Drag N Drop: In order to add a prefab to the current scene you don't need to use Add Scene. You can simply drag from the panel browser the desired prefab to the hierarchy.

![prefab4](https://user-images.githubusercontent.com/25633904/58838241-67523780-865e-11e9-8dbd-ee87d90e3b08.gif)

- Spawn Prefab: During runtime, it is useful to spawn objects like items for instance. Now in the module scene you have 2 methods *Spawn(...)*. In this methods you fill the name of the prefab and if you want to, the parent where the prefab is gonna be instantiated. The difference between them is that in the second method we can also set the position and rotation of the prefab.

- If a prefab is not found, we can still load the scene with the latest changes that the GameObject had.

- Even if you uncheck the isPrefab checkbox, the Prefab won't be deleted, so you can rebind it again when you check on.