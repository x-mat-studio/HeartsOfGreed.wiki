# Overview
**_Hearts of Greed_** is a isometric RTS game based in the use of **heroes** and focused on **combat**; rather than in resource management of a big military force. We want to make a fast-paced combat-driven RTS of quick matches of 15-20 minutes with an "action" structure keeping all the core elements that constitute a RTS game.

**The player will control few -but powerful- heroes** that, from a starting base, will have to conquer all the enemies structures in a colonization structure; all shrouded in a serious & hardcore tone.

The core differentiation in the colonization from other similar games, is the focus on the **day/night cycle**. The heroes will conquer the enemy bases during the day but, during the night, they will have to shelter themselves in one of their bases, trying to defend them from the swarm of incoming enemies!

<br></br>

# Narrative Structure
## Plot Summary
The plot revolves around a government official trying to recover the information on particle disintegration technology, which was lost when a radical branch of the party he was working with stole it for personal gain. Consequently, he sends a squad with the mission to retrieve it.

## In-Game Correlation
There are various elements that try to connect the narrative with the in-game limitation to make it more credible:
<ul>
  <li>The final base is the last objective. To avoid the player going directly to it, we made it so that the last door requires a code generator from other bases.</li>
  <li>Since the gameplay was based on heroe-centric characters, we made the main narrative force a limited squad.</li>
</ul>
  <li>We used the city driven conflict to create a map with a immersive & believable city, but still follows the desired level pace. </li>
  <li>The resources are not as important in-game; since,  the narrative is based on  an scoundrel.  </li>
  <li>The archetype of each hero corresponds with their backgrounds, as well with the "crude" past.  </li>
</ul>

## Story Elements

- **Protagonist**: the commander of the squad, who recieves the orders to retrieve the information.
- **Obstacles**: the external conflicts are both the various mobs that attack them, as well as the fact that the information is found behind a locked door. At the end, the player is presented with an internal conflict, in which he has to decide based on his principles what to do with the information he has in his hands.
- **Objective**: the information about particle disintegration.
- **MacGuffin**: the objective is a MacGuffin that serves purely to generate a plot.
- **Deus EX Machina**: this game has none of this.
- **Antagonist**: the antagonist can either be their superior or the wildlife, depending on what choice the player makes.


## Story Main Themes
This is a story about **greed**, the worth of human life, sacrifices, morality and the prize to pay for your actions, but also about the power of technology and how much we can invent without corrupting ourselves with the power we bring into existence. 

<br></br>

# Game Pillars
The main elements that our game is based on:

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Game%20Design%20Document/game_pilars.png)

# Game Flow
This is the expected game flow:

![Game Flow Diagram. To see it in Full Resolution click HERE](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Game%20Design%20Document/Game_Flow_Chart.png)
_Game Flow Diagram. To see it in Full Resolution click [HERE](https://raw.githubusercontent.com/x-mat-studio/HeartsOfGreed/Wiki/Game%20Design%20Document/Game_Flow_Chart.png)_

Obviously, this flow chart can change depending on the player's actions & the development of the game; but this is the general & expected path. 

## Core Game Loop

_![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Game%20Design%20Document/core_game_loop.png)_

### Phases

### Starting Point
- The player will start controlling **Gurren**.
- The player will start controlling 1 base with 0 resources.
- The player will start at the beginning of the **first day**.

### Day Cycle
- The day is the cycle where the **Player takes action** in order to achieve his Long-Term goal. He/She can perform these actions (As Indicated in the flow Chart):
	- **Build/Upgrade Instances** (Check [Building Bases](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#building--bases) & Upgrading](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#upgrading-system)).
	- **Revive/Check Heroes** ([Check Unit Death](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#unit-death)).
	- **Explore to Raid Bases** (Check [Combat](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#combat) & [Base Raiding](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#base-raiding)).
- If the Player **conquers all the Bases, wins**; if he/she loses all units loses & the game ends.
- **Day lasts 5min.**

### Night Cycle
- **The night is the cycle where the player will be on the defensive spectrum of combat.** He/She will defend against the enemy forces that try to raid the ally bases.
- It is important to remember that **Heroes suffer a penalization for not being outside a base during the night**.
- **The Raid can occur at the player's most advanced base & the first one**.
- **The number of enemies depends on the night** that the player finds himself/herself in following the next: 
	- Number of Raiding Enemies = 2*x +10 (Being X the number of night).
- If a player **loses all of his/her bases or loses all units, loses** & the game ends.
- **Night lasts 3min**.

<br></br>

# Gameplay
## Objectives
The main objectives of the games are, divided by time:
- **Short-term objectives**:
	- **Day**: conquer the following base.
	- **Night**: defend the conquered bases.
- **Mid-term objective**: upgrade your heroes, bases & grow stronger as you have more options.
- **Long-term objective**: conquer all the enemy bases.

These objectives may seem rather simple, but the player will have to deal with the enemies' resilience & overwhelming power with strategies & mastery in combat.

## Win/Lose Condition
- **WIN**: the player will win if **all the enemy bases are conquered**.
- **LOSE**: the player will lose if one of these scenarios happen:
	- All the **heroes die**.
	- All the **player's bases are taken by the enemy**.
<br></br>
## Gameplay Systems
### Combat
#### Definition
- The combat will be a real time high-paced based in the micromanagement of powerful units with special abilities & in the micromanagement of resources to base raiding tactics.
- The Key Point of the combat is to utilize the army of few -but powerful- heroes to strike down the enemies' swarm-style army,  with a lot of weak units. 
The feel we reproduce is one of conquest of a far stronger race to a swarm of weaker units.

In a Unit level, the combat will be divided in:

#### Heroes
- **Strengths**:
	- Raw strength superior to the enemies.
	- Access to special abilities, such as Passives & Actives.
	- Tactically superior.
	- Can be resurrected on death, for a cost. (See [Unit Death](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#unit-death))
- **Weaknesses**:
	- Army of few men.
	- Disadvantage at the start of the game.
	- Slow at stockpiling resources & upgrading/building structures.

#### Enemies
- **Strengths**:
	- Army of a LOT of units
	- Massive unit production & resilience.
	- Efficient at gathering resources & restoring bases.
	- Night owls; their performance during the night far outcasts the diurnal.
- **Weaknesses**:
	- Weak Units.
	- Strategically poor.
	- Predictable.

 #### Day
 During the day, it's the player's during to invade the enemy bases &, alongside the other systems, advance to the conquest of the enemies.
 #### Night
 During the night, since the heroes can't stay outside & have to retrieve to the base, it's the player's time to defend the bases from the constant raids the enemies' will do upon the main & most advanced allies' base.
..

#### Combat Interaction
- Once a Unit is commanded to attack an other one, this will travel to the minimum distance in order to hit the character.
- If the unit is already in range of executing an attack, it will not move & execute the attack.
- The attack will be launched at the unit's Atk. Spd. & reduce the target's HP by it's DMG stat.
- If a unit is attacking one target and it goes out of range, the attacking unit will follow it until the target is on range again, then the attacking unit will resume it's attack.
- If a unit receives another order besides attacking, it will stop attacking once it finishes the current attack (if any) & execute the next order.
- If a unit kills an enemy, does not receive an action & it has enemies at sight, it will attack the next enemy automatically. 

#### Unit Death

- **Hero**:
	- Once a Hero dies, enters a "critical state" & it's brought back to the nearest base.
	- In order to bring a Hero back to the combat, you must pay 500 Resources.
	- If the previous conditions are completed, the hero will be resurrected at the base it was brought to.
	- If the base is conquered meanwhile the Hero is been treated, the Hero dies.
	- Heroes maintain their level on reviving. 

- **Enemies**:
	- Units simply cease to exist.
- **Structures**:
	- If the structure is a building, it does not disappear, but can be repaired with an specific amount & type of resources & wait a certain amount of time.
	- If the structure is an Instance, it disappears.

#### Abilities Usage
- For an ability to be used, you need to have enough E & for that ability to not be in cooldown.
- Once an ability is used, it will reduce the E of the unit that has used the ability by the cost specified in the ability & start a cooldown.
- Every ability has it's own cooldown (measured in seconds) & it will make the ability unusable by that amount of time.

***

### Enemy's Attack Patterns
Aside the strategy of enemies (Check [Game Flow](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#game-flow)), the enemy patterns will be divided in:
- **Day**:
	- Enemy bases have a "defensive radius", if an ally unit enters this radius they will be targeted by the enemy & engage Combat with it (Check [Combat Interaction](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#combat-interaction)); if they leave, the enemy will not see it as a target anymore.

- **Night**:
	- The enemies will have the order to attack one base; in the raiding of it, they will attack whatever they have nearer.
	- If a enemy base is missing units (because they were killed), these units respawn.
***

### Building & Bases
- _Hearts of Greed_'s building system is based on the construction of instances & the repairing of the Buildings in the different Bases ([Check Structures](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#combat-interaction)).

- Every Base has an area in which you can build Instances to; this area is designated from the CORE of the base in a radius of 10m & with a maximum of 7 instances.
***

### Upgrading System
The feel of progression of _Hearts of Greed_ is based in the strengthening of Heroes for the offence & the upgradeable defense mechanisms for the defense:

 #### Heroes

- Every time a hero slays an enemy or the player conquers a base; a hero is rewarded with XP.
- Once the threshold for the next level is surpassed, the Hero levels up.
- Leveling Up means a full HP & cooldown reset + a raw stat increase. (Check [Heroes' charts](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#ridosi-pullarc-the-unparalled-warrior).)

 #### Defense Mechanisms
- The turrets can be upgraded by selecting the Defense Station and spending a certain amount & type of resources (Check [Turret's chart](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#instances))
- If a type of turret is upgraded, all the turrets that will or already are built will be of the upgraded level.
- If the base is lost, the upgrade level returns to 1.

***

### Base Raiding
The raiding of a base goes as follows:
- The raiding finishes when the base's core's HP reduces to 0.
- Once this happens, all the defensive systems are shut down (not destroyed) & the base goes in a "neutral mode".
- Then one side, the player or the AI, can reclaim the base for them performing an action called "Repairing".
	 - "Repairing" is an action that every unit has that takes 10s to perform and leaves the unit invalid. It can only be performed in a neutral core.
	- If the unit that is performing "Repairing" gets attacked, it stops the action.
	- If the "Repairing" action is successful, the base is reclaimed & all the defense systems become allies.
- Repairing a base gives 550 XP.
***

### Resource Generation
- Ownership of a base generates passive income: We will show little units "harvesting" minerals as a aesthetic touch, but it's merely cosmetic.

- The amount of resources generated per base depends on how many nights you have hold it. 0 nights, 2 ud/s. of resource. 1 night, 3r./s 2+ nights, 4r./s

- This works as an incentive for the player to really defend outer posts, since losing a base and re-capturing it resets this counter.

We expect the player to gather around 2.500 resources in total before finishing the game (taking into account estimated play time and a steady acquisition of bases)

***

### Units Statuses
- These are all **the statuses units can be in**:
	- **Idle**: the unit is still on place.
	- **Moving**: the unit is moving to a destination.
	- **Attacking**: the unit is attacking & repositioning to attack an hostile unit. 
	- **Repairing**: the unit is repairing a Core; being attacked interrupts this action.
	- **Performing a skill** _(Heroes Only)_: a special active skill is being performed.
	- **Dead**: the unit died.
- Note that **units are vulnerable to attack in al statuses** expect death.

***

### Unit & Structures' Interaction
- **Unit - Unit Interaction**
	- Attack: if the units are opposite sides, they can attack each other. (Check [Combat Interaction](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#combat-interaction))
- **Unit - Structure Interaction**
	- Attack: if the unit & structure are opposite sides, they can attack each other. (Check [Combat Interaction](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#combat-interaction))
	- Repair: if the structure is neutral, the unit can perform "Repair" into it. (Check [Base Raiding](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#base-raiding))
- **Player - Core Interaction**
	- Build Barricade: if you have the resources, this option is available to you. 
	- Build Turret: if you have the resources, this option is available to you. 
- **Player - Defense Station Interaction**
	- Upgrade a type of Turret: if you have the resources & you have not reached the max. upgrade level, this option is available to you. 
- **Player - Unit Interaction**
	- Select Unit.
	- Order to Move: once a unit is selected, you can clear anywhere on the map & the unit(s) will go to that place, finding the shortest path & avoiding immovable obstacles.  
	- Order to Attack.


***
### Movement
- As specified in the Units  Unit & Structures' Interaction, the units will move thought the map. How this movement will work is as follows
	- The **game map is based on tiles** (Check the [Map section](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document#map)), units will move though this map according to his Mov. stat.
	- This movement across tiles accepts **left, right, up, down & diagonals**.
***
### Screen
The screen is **divided into a map area displaying the game world, units, and buildings, and the User Interface**, containing command and production controls and  a _minimap_, used to overview of the entire world.
***

### Camera
- The camera will be an **isometric perspective** of the world from an **aerial viewpoint**.
- Is capable of doing **zoom-in & out**.
- **Can be moved though all the map**.

<br></br>
# Stats
Since our game is combat based, there is a clear explanation of **all the stats that make the units**. Not all the units _have_ all the stats, this is just a general description of the global scope of the game. All the detailed stats for each unit are detailed in UNITS.

The stats are differentiated in _Unit_ & _Universal_; this distinction is made since the _Unit_ stats can change between units but the _Universal_ one are shared though all the cast.

##  Unit Based
* **Hit Points** (HP): determines the max. amount of damage a unit can take before it dies. _(Ex. 500)  (Goes down when attacked, restores when not in battle)_

* **Energy** (E): used to perform special actions during battle, determines if an action can be taken _(Goes down when performing an specail action, restores w/ time)_

* **Attack Damage** (Atk. Dmg): determines the amount of damage the unit will cause in an attack _(Ex. 200)_

* **Attack Speed** (Atk. Spd): determines the number of times a unit can attack in a second. _(Ex. 1.5)_

* **Attack Range** (Range): determines the range in which the unit can attack others. _(1 is the default for melee units) (Ex. 20m)_

* **Movement Speed** (Mov): determines how fast the unit will travel through the map in one second. _(Ex. 20)_

## Universal

* **HP recovery**: all units will recover 10 HP per second.

* **Energy Recovery**: all units will recover 5 E per second.

* **Vision** (No Fog of War): all units will "see" though 10m in all directions.

* **Measure Units**: be ware tat 1 meter = 1 tile in-game.

# Units
## Heroes
##  **Ridosi Pullarc**, the Unparalled Warrior

Here goes an sprite of our hero :D

* **Height:** 192 cm
* **Weight:** 110 kg
* **Age:** 40 years
* **Blood type:** B
<br>

* **Title:** _The Unparalled Warrior_
* **Origin:** Washington D.C, USA
* **Academy:** Special Air Forces
* **Weapon:** The Omniblade

***
#### Character Quotes
   * _Lucky you.  About to be killed by a legend!_                         
   * _To fight.  To die.  Get ready for the afterlife._                      
   * _Oooh goody!  A challenger.  Who's stronger?  Hint.  Me!_        
   * _To call me 'awesome' is an understatement._                              
   * _Using my full strength is unnecessary for wimps like you._     
   * _Hmm, not bad.  I have met the second strongest in the world._       
   * _Was all my work for naught?  Or am I too damn good?_     
   * _What a fight, I'm speechless... not!_    
***

### Personality
Ferran, do the thing.

### History
Ferran, do the thing.

### Resolve to Fight:
Ferran, same old same old; I am right?

### Fighting Style
Once we have the full lore, I'll take care of this one.

***

### Stats

**Level** | **HP** | **E** | **Atk. Dmg** | **Atk. Spd** | **Range** | **Mov** |  **Next lvl. XP** |
|---|---|---|---|---|---|---|---|
|1| 400 | 200  | 75 | 1.1 | 1 | 4 | - |
|2| 450 | 230  | 80 | 1.175 | 1 | 4.2 |350 |
|3| 520 | 260  | 90 | 1.25 | 1 | 4.5 | 950|
|4| 670 | 310  | 95 | 1.325 | 1 | 4.8 |2000 |
|5| 770 | 380  | 105 | 1.45 | 1 | 5.2 | 3250|


#### Abilities

* **Passive**:

	* **All Mighty Hero** -  50%+ speed while not in combat; 30%- damage taken in combat
*  **Active**:

	* **Brave Charge** (50E & 8s cooldown) - Ridosi charges into a designated area (with a maximum range of 20m) exploding on impact dealing +100% damage to nearby enemies & slowing them down for -100% Mov for 2s.

***

##  **Tale**, the Masterful Tactician

Here goes an sprite of our hero :D

* **Height:** 178 cm
* **Weight:** 70 kg
* **Age:** 40 years
* **Blood type:** O+
<br>

* **Title:** _The Masterful Tactician_
* **Origin:** Rio de Janeiro, Brazil
* **Academy:** Special Air Forces
* **Weapon:** The Hunter's Mark

***
#### Character Quotes
   * _Clear your thoughts and you might win.  Not!_                         
   * _Stop shaking!  One slash and it's all over._                      
   * _Hey!  That's my face!  You're meat, beanhead._        
   * _You almost scratched my perfect face!  Oooh, to think of it._                              
   * _A perfect attack and deadly handsome.  I am too much!_     
   * _The moment I drew my sword, the fight was over.  Ho-hum._       
   * _Even if you imitate me, you still can't get a date._     
   * _Life is like a stewed peach in a lot of syrup.  Ukyo._    
***

### Personality
Ferran, do the thing.

### History
Ferran, do the thing.

### Resolve to Fight:
Ferran, same old same old; I am right?

### Fighting Style
Once we have the full lore, I'll take care of this one.

***

### Stats

**Level** | **HP** | **E** | **Atk. Dmg** | **Atk. Spd** | **Range** | **Mov** | **Next lvl. XP** |
|---|---|---|---|---|---|---|---|
|1| 250 | 500  | 30 | 2.3 | 8 | 3 | 300|
|2| 280| 550  | 34 | 2.725 | 8 | 3.4 | 700 |
|3| 310 | 600  | 41 | 3.0 | 8 | 3.85 | 1700 |
|4| 340 | 660  | 49 | 3.325 | 8 | 4.1 | 2600 |
|5| 370 | 730  | 52 | 3.725 | 8 | 4.4 | - |

#### Abilities

* **Passive**:
	* **Tactician Knowledge** -  all the units that get hit by Tale will loss 1% of their total HP during 1s (This does not stack).
*  **Active**:
	* **Death Rain**  (80E & 6s cooldown)  -  in a circular area of 5m of choosing of the player in an area of 20m; slows down enemies by -60% while they're travelling the area.

***

##  **Spark**, the Engineer's Masterpiece

Here goes an sprite of our hero :D

* **Height:** 210 cm
* **Weight:** 350 kg
* **Age:** 2 years
* **Blood type:** Pure-Metal
<br>

* **Title:** _The Engineer's Masterpiece_
* **Origin:** Unknown 
* **Academy:** Military Combat Data
* **Weapon:** Mark 01 Rifle

***
#### Character Quotes
   * _Clear your thoughts and you might win.  Not!_                         
   * _Stop shaking!  One slash and it's all over._                      
   * _Hey!  That's my face!  You're meat, beanhead._        
   * _You almost scratched my perfect face!  Oooh, to think of it._                              
   * _A perfect attack and deadly handsome.  I am too much!_     
   * _The moment I drew my sword, the fight was over.  Ho-hum._       
   * _Even if you imitate me, you still can't get a date._     
   * _Life is like a stewed peach in a lot of syrup.  Ukyo._    
***

### Personality
Ferran, do the thing.

### History
Ferran, do the thing.

### Resolve to Fight:
Ferran, same old same old; I am right?

### Fighting Style
Once we have the full lore, I'll take care of this one.

***

### Stats

**Level** | **HP** | **E** | **Atk. Dmg** | **Atk. Spd** | **Range** | **Mov** | **Next Lvl. XP** |
|---|---|---|---|---|---|---|---|
|1|  325 | 400  | 40 | 1.5 | 5 | 1.75 |350  |
|2| 355| 450  | 45 | 1.75 | 5 | 1.85 | 950 |
|3| 385 | 505  | 53 | 2.2 | 6 | 2.05 | 2000 |
|4| 410 | 560  | 60 | 2.6 | 7 | 2.15 | 3250 |
|5| 450 | 600  | 80 | 2.925 | 8 | 2.45 | - |


#### Abilities

* **Passive**:
	* **Overwhelming  Metal** -   all the visible turrets get a +15% in Atk. Spd. & +25% in DMG.
*  **Active**:

	* **Little Boy** (30E & 4s cooldown) - throws a grenade to a designated area with a range of 10m that explodes when it touches the ground with an area of 3m & dealing +300% damage.

***

## Enemies

| **SPRITE**  | **DESCRIPTION**  | **HP** | **E** | **Atk. Dmg** | **Atk. Spd** | **Range** | **Mov** | XP|
|---|---|---|---|---|---|---|---|---|
| ![](https://raw.githubusercontent.com/x-mat-studio/HeartsOfGreed/Wiki/Art%20Bible/Alien.png)  | The bulk of the enemy forces, they are weak but fast & come in large groups| 40 | 0 | 10 | 2.5 |1 | 6 | 25 |

## Structures
There are 2 types of structures in _Hearts of Greed_:
### Buildings
These ones are permanent and cannot be build by the player; if they're destroyed, they can be repaired to make them operative again.
| **NAME**  | **DESCRIPTION**  | **HP** | **E** | **Atk. Dmg** | **Atk. Spd** | **Range** | **Mov** | XP on destroy|
|---|---|---|---|---|---|---|---|---|
| **Core** | The heart of the base, if destroyed, all the other base functions are shut down.| 1750 | - | - | - |- | - | 275|
| **Defense Station** | All the base defenses are controlled & managed here. | 850 | - | - | - |- | - | 135 |


### Instances
The Instances are structures that can be destroyed & re-built in the base area of construction. These ones are limited on how much of them you can build in a single base.
| **NAME**  | **DESCRIPTION**  | **HP** | **E** | **Atk. Dmg** | **Atk. Spd** | **Range** | **Mov** | XP on destroy | Build Cost |
|---|---|---|---|---|---|---|---|---|---|
| **Turret** | The primary defense mechanism of a base; will strike enemies from a long distance| 175 | - | 10 | 3.25 | 8 | - | 75 | 350 |
| **Turret Upgrade** | Upgrade to the turrets, gives a boost to stats (Max. 3)| +45 | - | +5 | +0.5 | 8 | - | +15 | 500 |
| **Barricade** | Strategic structures used to slow down enemies & close paths. | 800 | - | - | - | - | - | 35 |150 |

# Map
## Level Design

## Fog of War & Vision
- The **Fog of War** is a key component of any RTS game and _Hearts of Greed_. Depending on the color of it's drawing, the map areas will have the following statuses:
	- **Black**: indicates that the area is unexplored.
	- **Grey**: indicates that the area has been explored at some point of the game but it's not currently visible by any allied unit. Terrain is seen though this status, but not enemy units or Instances.
	- **Clear**: indicates that the area is visible but any allied unit or buildings. Sees units & buildings clear as day; they are also shown in the _minimap_.

## Minimap
- The _minimap_ will show a complete vision of the map, being the camera (represented by a border white square) a 1/8 of it.
- In terms of how the information if displayed,  the statuses remain the same for the minimap than in regular Fog of War gameplay; being units visible represented by a 3px square & building by a 5px equilateral triangle (Blue color for allies, red for enemies),



# How to Play
## Game Learning
At the start of the game, the **player will receive instructions of his/her short, mid & long-term objectives** & also a quick look to all the game systems (This part can be omitted).
Also, will be introduced to a quick dialogue sequence where he/she will be set in the setting of the world.

Besides this, during the gameplay, the heroes sometimes will **give advice to the player** on how to proceed, e. g. "We are low on resources" or "It's risky, but I'll do it!".

## Controls

<p align="center">
<img src="https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Game%20Design%20Document/mouse%26keyboard_controls.png">
</p>

### Camera
- WASD to move the camera
- Mouse drag to move the camera
- Click on _minimap _to move the camera

### Units & UI interaction
- Left click to select units & interact with the User Interface
- Left + drag to select multiple units.
- Right click anywhere on the map to order selected unit(s) to move.
- Right click on an enemy to order selected unit(s) to attack it.

### Shortcuts
 - Right Click + A to make the selected units attack the nearest enemy.

<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/General-Analysis) or the [Next Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***
