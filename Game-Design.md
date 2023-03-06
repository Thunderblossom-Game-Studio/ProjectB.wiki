**Game Design Documentation**


[GDD](https://tinyurl.com/tb-gdd)


# **_PvP Overview_**

## Pre-game 

The PvP games will begin in the pre-game lobby, here the player will also be able to choose their weapon loadout as well as pick the map they will be playing on (by vote, random selection or party leader choice). Then players can wait for opponents and teammates to join and ready up before starting a match.


## _**PVP Core loop**_

The players on each team will spawn into the selected level, there will be two spawn points on the map one for each team. There will be three players on each team. both the spawn points will be close to the centre of the map. Each team’s spawn point will also be a bank where the players can drop off the packages they collect. Doing this will raise the respective team’s score. 

The teams will have a short countdown before being prompted to start collecting packages. The map will have dozens  packages scattered around the map. The value of the packages will increase the further away it is from spawn as the risk of delivering these will also increase. These package locations will be pre defined by Level Design. There will also be extra high value packages which can only be obtained from defeating mini bosses or completing other trials.  

Players will also be able to steal or destroy packages that enemy team members are delivering. This can be accomplished by destroying the enemies vehicle. 

The game will end as soon as a team reaches the required score. However, there will also be a timer that ends the game after 10* minutes and gives the victory to the team with the highest score and calls a draw if the teams are tied. 

## **_PVP AI_**

PvP will contain multiple AI units, these will include:

* mini bosses
* traffic ai

# **_Gameplay Mechanics_**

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

## **_Packages_**

### **_Packages Values_**

The packages the players can find will have four rarities : 

* Low Value: 2 Points*
* Medium Value: 5 Points*
* High Value: 10 Points*
* Gold Package: 25 Points* (Visable at all times when spawned, has one of the random effects and gives it to all teammates, when picked up this is the only package the player can hold) the only package which drops on the player dying.
* Medium and High Value Packages will spawn in locations that are more difficult to reach. (Subject to balancing.)
* When player dies the packages get destroyed with them.

### _**Package Effects**_

Packages also have a chance of giving the player passive effects on the vehicles carrying them. These effects also stack accordingly: 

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
* Normal Package (No Effect) (Has 50% spawn rate)

