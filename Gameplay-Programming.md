Gameplay programming documentation

# **_Collectable Manager_**

Used to manage collectables, create new collectables within the “Collectable Manager” script. Required in the scene for collectables to function.

## **_Inspector Fields_**

* collectablePrefab [Collectable]
* collectablePoolDefault [int]
* collectablePoolMaximum [int]

CollectablePrefab 
>  Prefab of base collectable.
CollectablePoolDefault 
> Default capacity of the collectable pool
collectablePoolMaximum 
> Maximum capacity of the collectable pool.

## _**Public Methods**_

* GetCollectable(CollectableType) [Action]
* SpawnCollectable(CollectableType, Vector3) [void]
* DestroyCollectable(Collectable) [void]


