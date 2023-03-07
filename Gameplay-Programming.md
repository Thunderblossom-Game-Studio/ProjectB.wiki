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

# **_Blimp_**

The Blimp prefab as well as a placeholder bomb prefab can be found in: ProjectB/Assets/_Developers/GP/AntonN/Prefabs

The Blimp has two main scripts attached to it. The Blimp script and a Route User script. In the indicator you will find several variables and attributes you can modify, as seen below.

The main ones you need to worry about are the following:
-Make sure you drag in whatever the projectile you want the blimp to throw out in the 'Droppable Object' field.
-You can move or assign a different Drop Point, which is the exact place where the bomb or projectile will be thrown out of.
-Detection Layer needs to be set to whatever layer the object that you want the blimp to bomb to be.
-Drop Rate will modify how fast the blimp drops bombs.
-Cooldown Time is how long it takes for the blimp to start moving again after attacking.
-Detection Height is from how high you want the blimp to be able to see the player. A raycast is shown in-game for debugging purposes so you can physically see the line.
From the RouteUser script you can control the move speed and rotation speed of the blimp when it moves along the routes using the BlimpPath script.

The routes script allows you to add as many "waypoints" to your route as you like. Just click the + icon in the Route section and you can add "points" then move them around and the blimp will follow that specific path in order and return to the beginning at the end to close the loop.
Also, always remember to include NetworkManager so physics such as rigidbody work in your scene!