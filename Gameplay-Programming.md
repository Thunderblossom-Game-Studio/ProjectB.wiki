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

The Blimp has two main scripts attached to it. The Blimp script and a Route User script. In the inspector you will find several variables and attributes you can modify:

The main ones you need to worry about are the following:
* Make sure you drag in whatever the projectile you want the blimp to throw out in the 'Droppable Object' field.
* You can move or assign a different Drop Point, which is the exact place where the bomb or projectile will be thrown out of.
* Detect Layer needs to be set to whatever layer(s) the object that you want the blimp to drop bombs on to be. (Set to Car by default)
* Raycast Layer should be set to the layer you want the blimp to be able to collide with. (Set to Car, Ground by default)
* Drop Rate will modify how fast the blimp drops bombs.
* Seconds to Bomb Drop is how often do you want the blimp to make "drops". (You can still drop multiple bombs at once through drop amount).
* Cooldown Time is how long it takes for the blimp to start moving again after attacking.
* Sphere size lets you customise the size of the sphere, which is the area that the player can be detected in.
From the RouteUser script you can control the move speed and rotation speed of the blimp when it moves along the routes using the BlimpPath script.
* Drop Amount lets you chose how many bombs you want the blimp to drop at once.
* Raycast distance is how far you want the blimp to reach and detect on the y-axis.
*You can change the drop delay, which is how long after a bomb has been dropped, the blimp will ignore the player for, and will only continue attacking once the delay period has ended.

The routes script allows you to add as many "waypoints" to your route as you like. Just click the + icon in the Route section and you can add "points" then move them around and the blimp will follow that specific path in order and return to the beginning at the end to close the loop.
Also, always remember to include NetworkManager so physics such as rigidbody work in your scene!
Also, for networking, you will likely need a NetworkTransform component and other components in order for the blimp to work with FishNet. See Networking documentation on GitBook for more info.

# **_Shrinking Zone_**

The shrinking zone prefab can be found in: ProjectB/Assets/_Developers/GP/AntonN/Prefabs.

The shrinking zone has the following attributes that can be modified:
* Waves is a list you can add to by clicking the plus icon. You can have as many or as few waves as you want. The wave number can be assigned to order your waves, the wave size will determine how much it will scale on each axis, and the duration is how long that wave will take to scale.
* Seconds to next wave is how long the timer will be between each wave, counting down to the next.
* Wave change delay is how long there is a wait period between the wave changing and the next countdown starting.
* Countdown timer text allows you to customise the UI text for where you want the countdown to show up in Game view.

There is also a collision script attached to the "visual" object so any object in the Car layer that collides with the zone will take damage.
The shrinking zone currently remains unused and some elements might be reused for sandstorm.

# **_Sandstorm_**
Sandstorm overlay:
* Visual effect of the sandstorm.
Seconds to sandstorm:
* Time interval between each sandstorm "wave".
Minimum range on X:
* The minimum of how far the sandstorm can randomly spawn on the X-axis.
Maximum range on X:
* The maximum of how far the sandstorm can randomly spawn on the X-axis.
Minimum range on Z:
* The minimum of how far the sandstorm can randomly spawn on the Z-axis.
Maximum range on Z:
* The maximum of how far the sandstorm can randomly spawn on the X-axis.
Countdown timer text:
* The UI element for the timer that counts down to the next sandstorm.