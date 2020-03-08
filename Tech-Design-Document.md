# Index
* [**Tech Design Document**](https://github.com/x-mat-studio/Project-2/wiki/Tech-Design-Document)<br>
    * [Introduction](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#introduction) <br>
    * [Technical Goals](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#technical-goals) <br>
    * [UML](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#uml) <br>
    * [Code Style](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#code-style) <br>
    * [Branching Guidelines](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#branching-guidelines) <br>
    * [Version Guidelines](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#version-update-guidelines) <br>
    * [Target Hardware](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#target-hardware) <br>
    * [Performance budget](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#performance-budget) <br>
    * [Data Layout](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#data-layout) <br>
    * [External libraries](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#external-libraries) <br>
    * [External Tools](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#external-tools) <br>
    * [Build method](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document#build-delivery-method) <br>

# Technical Design Document
## Introduction:
- This is the technical design document for Hearts of Greed, a 4 months project made by university students.<br/>
- The project will be made by using C++ and SDL (more information below).<br/>
- Our main objective is to make the game run stably in our university computers.<br/>
## Technical goals:
* Create and manage a day-night cycle.<br/>
* Implement simplistic AI that gives orders to enemies.<br/>
* Optimize pathfinding algorithm to deal with large groups of enemys.<br/>
* Fog of war that shows the zones as you saw them last time even if it has changed, until you explore that zone again.<br/>
* Have champions with different abilities with different effects.<br/><br/>

## UML:
This UML is an overview of the basic structure of the code and the most important systems of classes.<br/>

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Tecnical%20Design%20Document/TDD%20UML.vpd%20copia.png)
## Code Style
### Naming conventions
**All code must be written in english.**<br/>
**Try to always use short but meaningful names.**<br/>
* Defines: NAME_DEFINE.

* Variable: nameVariable.
  * Use nouns or adjectives.
  * If the variable is an integer iterator for a loop, use the letters i, j, k, l.
  * Generic variables must be written using the same name as their type.

* Class: NameClass.
  * Always use nouns.
  * Instances of the classes must be written as variables.
		
* Function: NameFunction.
  * Always use verbs.

* Enum: NAME_ENUM.
  * Enum items: same nomenclature as enums.
<br/><br/>

### Coding
**Headers:**

* Never define functions inside of a header.<br/>	

* Priorize using private and protected for variables and functions: use getters and setters to access them.<br/>

* Use constant variables for anything that must not be changed.<br/>

* Functions must be grouped by functionality, and variables by type: add an enter between each type.<br/>

* Constructors usage:<br/>

              Constructor::Constructor(var) : variable(var) {}<br/><br/>

	
**Functions:**
* Try to always make them shorter than 30 lines.
* Constant functions should almost never use mutable variables.
* Never use static functions.
* All variables that are not atomic must be passed by pointer or reference.
* Always clear names without dual meanings, pay special atention to the naming conventions.
<br/><br/>

**Conditionals:**
* If the conditional gets out of the screen, use space to divide it in more lines.
* Try not to abuse conditional operators.
* Dont use conditional operators with functions.
* Switch cases are recomended when you have to check one variable with multiple values.
* Never forget to put the brackets and use diferent lines for the condition and the thing that happens.
<br/><br/>

**Constants:**
* If a variable must not be changed during runtime, make it a const.
* If a funcion doesn't change any value, its imperative to make it const.
* Mutables are highly discouraged.
<br/><br/>

**Loops:**
* Try to always use for loops.
* If the iterator variable is an int, use the letters i, j, k, l (in this order).
<br/><br/>

**Defines:** Try to avoid them at all costs by using the XML.
<br/><br/>

**Enum:** Always use enum class.
<br/><br/>

**Containers:**
* Avoid using lists and strings.
* Try using vectors as much as you can.
* All containers must end with the name of the container.


### Spacing (function / if / while / switch…).<br/>

		//Comment (Try to not comment anything)
		Function() 
		{
			code;
		}

- Use 2 enters between different functions' declarations.
- Use control + k + d to align all spacing of code.

### XML<br/>
- Every XML needs to have a prologue and a comment below explaining what it is for.

                    <?xml version="1.0"?>
                    <!-- Config file for the game -->
- All elements and attributes must be written in lower case, and spaces will be written as low bars.

- All attributes values will be written following this nomenclature:

          <element attribute="attribute_value"></element>
- As our code supports loading animations from XML, here is a sample code on how to do it (inside the element animation):<br/>
         
         <animation_name name="animation_name" frames="number_of_frames_used"><br/>
         <frame pivot_y="p_y" pivot_x="p_x" time="time_in_frames" rheight="rectangle_height" 
         rwidth="rectangle_width" rposY="rectangle_position_y" rposX="rectangle_position_x"> </frame><br/>
         </animation_name >


 ## Branching guidelines:
- **Github Branching Structure:**

	- **Main Branch**: NO COMMITS will be uploaded to this branch. This will only contain the releases that will be generated at the end of every week. 

	- **Development Branch**: This branch will contain all the progress of the project and will function like the classical “main branch”.

	- **Feature Branch**: Every time a new feature with large codebase has to be developed, it will be done so locally. Once finished, the feature will be merged with the Development Branch after being tested.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Tecnical%20Design%20Document/branchingPolicyChart.png)
<br/><br/>

## Version update guidelines:
### Nomenclature: <br/>

(Version) Summary_of_the_performed_changes <br/>
	**(Example: 0.0.1.7 Collision added )**

- A brief description about the changes must be submitted with the commit. 
- The following nomenclature has to be followed when updating the version in a commit:
	1. Game Finished.

	2. Major Update (big progress or big feature implemented).

	3. Minor Update (minor changes).

	4. Solved bug.<br/><br/>


In case the current version is a release one, the nomenclature goes as follows: x.x.x.x-release (without a description in the title). 
### Feature testing: <br/>
- Every time a feature is supposedly completed it will have to be tested:

	- Locally: the feature must work by itself.

	- Post-merge: once the feature has been pushed to the development branch, it must be tested again in case someone did a feature push before the new feature was added.

Every bug discovered in the Development Branch will be posted in the corresponding tab in HacknPlan following the guidelines detailed in the bug report document. <br/><br/>

 
## Target hardware:
          CPU: Intel core i7 form the 7 generation.
          GPU: MSI GeForce GTX 1050 Ti 4GB.
          RAM: 8 GB DDR3.
          Free disk space: Less than 1 GB.
          OS: Windows 10.

<br/><br/> 
## Performance budget:
* The game must run at 60 fps.<br/>
* Game must need less than 1 GB of RAM in runtime.<br/>
* CPU usage hould be less than 70% <br/>
* Time of each frame:
  * 50%: Render.<br/>
  * 30%: Pathfinding, IA and entities logic.<br/>
  * 20%: Rest of the game logic.<br/><br/>
## Data Layout:
All assets of the game must be in the folder assets inside the Game folder, where we store all the dll.<br/>
The folders inside assets are:<br/>
* **Audio:** There must be 3 diferent folders:
  *  Music.<br/>
  *  Fx.<br/> 
  *  Voice_lines.<br/>

* **Fonts:** One folder for each font.<br/>

* **Gui:** Will contain all the gui atlas.<br/>

* **Maps:** One folder for each map.<br/>

* **Textures:** Will be divided in:<br/>
  *  Player.<br/>
  *  Enemy.<br/>
  *  Particles.<br/>
  *  Melee_hero.<br/>
  *  Ranged_hero.<br/>
  *  Gatherer_hero.<br/>
  *  Buildings.<br/>

## External libraries:
* SDL 2.0 (Simple Directmedia Layer):<br/>
	- Charging textures.<br/>
	- Charging fonts.<br/>
	- Handle audio.<br/>
	- Window.<br/>
	- Render.<br/><br/>
* C++ standard library headers:<br/>
	- Containers.<br/><br/>
* Pugixml:<br/>
	- XML processing.<br/><br/>
* Brofiller:<br/>
	- Performance test.<br/><br/>

## External tools:
* Visual Studio Community 2019.<br/>
* Tiled.<br/>
* Photoshop.<br/>
* Guithub.<br/>
* HacknPlan.<br/>

## Build delivery method:
### Build creation:
- Builds will be created manually following this steps:<br/>
	1. Select compilation release.<br/>
	2. Code generation multithreaded.<br/>
	3. Create build(Ctrl + Shift + B).<br/>
	4. Change the name of the release with the name of the game and the version.<br/>
	5. Delete all .pdb and .obj.<br/>
	6. Add assets files and all necesary dll.<br/>
	7. Add readme.<br/>
	8. Compress in .zip format.<br/>
	9. Push release to github.<br/>
### Release politics and schedule:<br/>
- Releases will follow the same nomenclature as commits, with the release termination instead of debug. <br/>
- Releases will be done once a week (Saturday or Sunday), and it will be used to test the game properly in release mode. 


<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible) or the [Next Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/QA-Plan).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***

