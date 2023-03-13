**Game Design Documentation**


[GDD](https://tinyurl.com/tb-gdd)


# **_PvP Overview_**

## Pre-game 

The PvP games will begin in the pre-game lobby, here the player will be able to choose their weapon loadout as well as pick the map they will be playing on (by vote, random selection or party leader choice). Then players can wait for opponents and teammates to join and ready up before starting a match.


## _**PVP Core loop**_

The players on each team will spawn into the selected level, there will be two spawn points on the map one for each team. There will be three players on each team. both the spawn points will be close to the centre of the map. Each team’s spawn point will also be a bank where the players can drop off the packages they collect. Doing this will raise the respective team’s score. 

The teams will have a short countdown before being prompted to start collecting packages. The map will have dozens of packages scattered across the map. The value of these packages will increase the further away it is from spawn as the risk of delivering these will also increase. These package locations will be pre defined. There will also be extra high value packages which can only be obtained from defeating mini bosses or completing other trials.  

Players will also be able to steal or destroy packages that enemy team members are delivering. This can be accomplished by destroying the enemies vehicle. 

The game will end as soon as a team reaches the required score. However, there will also be a timer that ends the game after 10* minutes and gives the victory to the team with the highest score or calls a draw if the teams are tied. 

PvP will contain multiple AI units, these will include:

* Mini-bosses - these will be AI enemies the player can fight for a valuable reward.
* Traffic AI - these AI are cars that drive around the map during a match, the players will have to manoeuvre through these cars while completing their tasks
* AI players - AI players will be used for the tutorial Level and can also be used as teammates or opponents in any PvP game. These AI will have the same goals and behaviours as the average player.

more information on these AI can be found in "AI Mechanics" 

# **_Gameplay Mechanics_**

## **_Vehicle_**

The player will play as a small delivery vehicle. This vehicle will have high speed and acceleration and be able to carry 2 packages at a time. The vehicle will also have a default Max HP of 100 (Subject to balancing)

Small Vehicles are effective at carrying packages over a small distance, moving back and forth with the protection of their team. Having low health this vehicle will need to use their speed in order to dodge attacks. This choice is less effective over large distances due to it's limited storage size, and being more likely to knock into objects.

### _**Health**_

Health can be affected by health increase packages which will increase the player's max health(see 'package effects' section).
Health will also automatically regenerate if the player is below 100HP and outside of combat. The rate of regeneration will be dependent on the vehicle's speed, the faster the player drives the faster they regenerate.
Upon health running out, the vehicle as well as the packages the player was holding will be destroyed and any effects cleared from the player.

### **_Movement Mechanics_**

_**Boost**_

The player will be able to boost throughout the match. This will allow the players to breifly go faster their regular Max speed. The player will start the match with 50% of their max boost. Boost will deplete at a rate of 10% per second and regenerate at a rate of 5% per second when not boosting.
When boost ends, player decelerates to their regular top speeds.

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

* Shoots Foam Darts
* Deals 10 damage
* Medium Range
* Fully Automatic
* Faster Rate of Fire, but not by too much
* Reload after 12 shots
* 1-second reload time

### **_Confetti Cannon_**

* Shoots ball of Confetti
* Functions as a launcher
* Deal 30 Damage
* slowed for 3 seconds
* Long Range
* Reload after Every Shot
* 2-second reload time

## **_Camera and Aiming_**

The player will control the camera with the mouse or right joystick. The default camera mode will be driving mode. This will be a fixed camera behind the car. Holding down left click or left trigger will switch the camera to combat mode. When using this mode the player can look 360° around their car and aim their weapon accordingly.
The player will also have a basic aiming reticle, successful hits will display a “Hit-Marker” around the reticle. Successful hits will also display the damage dealt (potentially just debug)

## **_Packages_**

### **_Package Value_**

The packages the players can find will have four rarities:

* Low Value: worth 2 Points and spawn close to the centre of the map
* Medium Value: worth 5 Points spawns further from base making deliveries more risky
* High Value: worth 10 Points and spawns in far out and hard to reach locations 
* Gold Package: 25 Points (Visible at all times when spawned, has one of the random package effects and gives it to all teammates, when picked up this is the only package the player can hold) the only package which drops on the player dying.

All Packages are destroyed when a player dies except for the gold package which is dropped 

### **_Package Effects_**

Packages also have a chance of having passive effects on the vehicles carrying them. These effects also stack accordingly:

* Normal Package (No Effect) (Has 50% spawn rate)
* Speed Package: (25% spawn rate)
- One Package: gives a 10% Speed Increase
- Two Packages: gives a 13% Speed Increase
- Three Packages: gives 15% Speed Increase
- Four Packages: gives a 20% Speed Increase
* Health Package: (25% spawn rate)
- One Package: gives +15 Max Health
- Two Packages : gives +25 Max Health
- Three Packages: gives +35 Max Health
- Four Packages: gives +50 Max Health


# AI Mechanics

## AI “Players”

### Overview

AI “Players” should be aware of the Game Objective of collecting and returning the most Packages for their team. They should manage Collecting, Returning, Fighting and Fleeing and act upon an optimised decision path. The AI will act as both Enemy Players as well as Teammates.
The AI will need to be able to use the weapons added to the game. As well as collecting Health, Boost and Ammo when required.

All mechanics in this document are currently aimed at the smaller, fast car. Once the second vehicle is added altered behaviours may be required.
Package Collection

### Basic Requirements

* Path to package locations and collect the package
* Awareness of Package Inventory limits (see GP document Vehicles section)
* Return to “Bank” when their Package Inventory is full


### Advanced Requirements (to be further specified)

* Decision making around package collection order based on distance and value


### Combat Basic Requirements

* Basic “Fight” against Player/Enemy AI behaviour using Ranged Weapons once implemented
* When in range will shoot at opponents within range.
* Basic “Flee” from player behaviour
* If on Low Health, attempt to run from Player towards closest Objective (Package, Pickup, Spawn, “Bank”)
* Knows it cannot enter the Enemy Team Spawn
* Awareness to avoid Environmental Hazards (see GP document EH section)



### Combat Advanced Requirements(to be further specified)

* Improved decision making in Combat (Fight, Flee, Retreat etc.)
* Tactical decisions on attacking Enemies Vs Gathering Packages




### Pickup Basic Requirements

* Basic Pickup location and utilisation when required
* Pickup Health/Boost/Ammo when below a threshold and close enough to a pickup



### Pickup Advanced Requirements (to be further specified)

* Improved use of Pickups (More natural integration into other pathfinding routines)


## AI Traffic

### Basic Requirements

* Triggered when a Player (AI “Player”) causes a nearby Event
* Event Examples:
> * Player breaks nearby traffic lights
> * Player crashes into the AI
> * Player crashes in nearby AI Traffic
* Different Events should effect AI Traffic in different vicinities
* When triggered the AI will Panic and Flee in the opposite direction to the Event
* Flee towards a point on a road in the opposite direction
* Panic for 4 seconds
* Panic states:
> * Panic state for driver who has been crashed into
> * Panic state for other drivers who witness a crash
> * Panic state for environment hazards (area of affection)



### Advanced Requirements

* The AI will Panic for a Duration and with a Strength of Reaction. 
* Duration: Bigger event longer duration
* Strength of Reaction:
* Small car crash near them = drive away basically normally
* “Big Event” occurs = Panicked driving, weaving from side to side, faster acceleration, higher top speed
* Line of Sight Check:
* If the AI is in the Area of Effect for an Event but cannot see it happen, they will not Panic




## “Mini-Boss” AI

### Overview

“Mini-Bosses” will feature in both PvP and PvE Gameplay. They will function as a different way for Players to get High Value Packages. For this first version, the AI will be using the Small Fast Car. An altered AI will be required for the Larger Vehicle. 


### Basic Requirements

* AI spawns with 1 High Value Package in it’s Package Inventory
* The AI’s goal is to survive and avoid the Players (AI “Players)
* Drives a small Loop on the map until disturbed
* Has an Aggro radius, when a Player enters the AI Flees
* AI will try to run and avoid players. 
* If it manages to get far enough from any Players, return to original Loop
* Does not respawn (Debug, respawn please) 
* Cannot pick-up Packages 
* Can collect Boost pick-ups
* Cannot collect Health Pickups (no effect on driving through) 
* Has 200 Health 
* Basic understanding and use of Boost
* Uses Weapons as with AI “Players”, but focused on fleeing



### Advanced Requirements

* Improved avoidance and fleeing ability
* May choose to attack Players if they are below a certain Health threshold
* Improved use of Boost


