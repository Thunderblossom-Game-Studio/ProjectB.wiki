**Game Design Documentation**


[GDD](https://tinyurl.com/tb-gdd)


# **_PVP_**

PVP Overview

In PvP matches the players will select a class/loadout before the match begins. At the start of a full round the players will be put into a team with three teammates. After all players are ready the round will start. Both teams spawn at their respective spawns in the centre of the map. These central spawns act as a “bank” where they can deposit packages to score points. 

Scattered across the maps are zones where packages will spawn. Players must pick up the packages and bring them back to their bank to accumulate points. When a point threshold is met or the timer expires the game will end. The AI opponent team will be collecting packages and fighting the player and their team.

Packages will have differing values based on where they spawn. More valuable packages will be found in more difficult to reach locations. Special AI opponents will exist on the map, each will have Golden Packages, they will have unique behaviour that will challenge the player in various ways. When defeated the player will be able to collect their package(s).


## _**PVP Core loop**_

4v4, teams will spawn in separate spawns in the centre of the map.
Teams will collect packages from the map, whilst also fighting the enemy team to destroy/steal the packages.
Packages will spawn in a defined area(s), high value packages will be more difficult to obtain, but allowing the enemy team to intercept whilst they are obtaining them.
Each team will deliver the packages to their central spawn location
The team that reaches the point value before the timer ends wins the game/round. Alternatively if the timer runs out before any teams reaches the point value then the team with the most points wins (a draw if the teams has an equal score)

PVP AI:

The “Mini-Boss” AI and Traffic AI as explained above will both feature in the PvP game mode.

# **_Gameplay Mechanics_**

## **_Packages_**

* Low Value: 2 Points*
* Medium Value: 5 Points*
* High Value: 10 Points*
* Gold Package: 25 Points* (Visable at all times when spawned, has one of the random effects and gives it to all teammates, when picked up this is the only package the player can hold) the only package which drops on the player dying.
* Medium and High Value Packages will spawn in locations that are more difficult to reach. (Subject to balancing.)
* When player dies the packages get destroyed with them.

### _**Package Effects**_

* Basic Packages
* Normal Package (No Effect) (Has 50% spawn rate)
* Speed Package:  (25% spawn rate)
* One Package: 10% Speed Increase
* Two Packages: 13% Speed Increase
* Three Packages: 15% Speed Increase
* Four Packages: 20% Speed Increase
* Health Package: (25% spawn rate)
* One Package: +15 Health
* Two Packages : +25 Health
* Three Packages: +35 Health
* Four Packages: +50 Health

## **_Vehicle_**

* A small vehicle
* Higher Speed and Acceleration
* Lower package carrying capacity:
* 2 Packages (Subject to balancing.)
* Max HP: 100 (Subject to balancing.

Small Vehicles are effective at carrying packages over a small distance, moving back and forth with the protection of their team. Having low health, this vehicle will need to use their speed in order to dodge attacks. This choice is less effective over large distances due to it's limited storage size, and being more likely to knock into objects.

### _**Health**_

Health can be affected by health increase packages, with health being regen'd based on speed of the car. 
Upon health running out, the vehicle as well as the packages the player was holding would be destroyed and any effects cleared from the player.

### **_Movement Mechanics_**

_**Boost: **_

Boost will be implemented to be the same for every vehicle type/class. (100 boost)
Will be consumed/replenished at the same rate for all players/vehicles. (+5 boost out of combat per second)
When boost ends, player decelerates to their regular top speed.

_**Vehicle Auto-Flip/Reset**_

Players will be given the option to reset their car to the correct orientation if the car becomes flipped or stuck
After a certain time-frame of non-movement, the player will be auto reset to a position where they can move
"Out of combat" here simply means the player hasn't taken damage in the last few seconds.

## **_Weapons & Damage_**

### **_Water Gun:_**

* Shoots “Water”
* Deals 5 damage per second
* Short Range
* Constant flow of water
* No Reload
* Max ammo: 10 seconds of continuous flow

### **_Foam Dart Gun (Nerf Gun):_**

* * Shoots Foam Darts
* Deals 10 damage
* Medium Range
* Fully Automatic
* > Faster Rate of Fire, but not by too much
* Reload after 12 shots
* > 1-second reload time

### **_Confetti Cannon_**

* Shoots ball of Confetti
* > Functions as a launcher
* Deal 30 Damage
* > slowed for 3 seconds
* Long Range
* Reload after Every Shot
* > 2-second reload time

## **_Aiming_**

* Player will aim with their mouse (non-steering joystick)
* When using mouse control the player can look 360° around their car
* Fixed camera in normal driving position (for when driving)
* Mouse aiming (for when aiming/looking around)
* Player will have a basic aiming reticle.
* Successful hits will display a “Hit-Marker”
* Successful hits will display the damage dealt (potentially just debug)


