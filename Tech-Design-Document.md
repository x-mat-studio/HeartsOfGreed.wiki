# Tech Design Document:

## UML:
### Code Style
**Nomenclature**


* Define: NAME_DEFINE.

    -Avoid using them.


* Variable: nameVariable.

    -Use nouns or adjectives.


* Class: NameClass.

    -Use allways nouns.

    -Class instances will be written as variables.


* Function: NameFunction.

    -Use allways verbs.

    -Everything that isn’t an atomic variable must be passed by reference or pointer. 



* Enum: NAME_ENUM.

    -Enum items must have the same nomenclature as the enums.

    -Allways use enum class.


Try to always have short but complete names.

Avoid using strings and lists, try using vectors.


**Coding**


Headers.

     *Priorize using private and protected for variables and functions: use getters and setters to access them.

     *Use constant variables for anything that must not be changed.

     *Group functions by functionality, and variables by type: add an enter between each type.

     *Constructors usage: 

                    Constructor::Constructor(var) : variable(var) {}

**Spacing** (function / if / while / switch…).

	//Comment (Try to not comment anything)
	Function() 
	{
		code;
	}

·Use 2 enters between different function declarations.
·Use control + k +d to align all spacing of code.
 Branching guidelines:
Structure The GitHub branching will consist of: 
• Main Branch: NO COMMITS will be uploaded to this branch. This will only contain the releases that will be generated at the end of every week. 
• Development Branch: This branch w ill contain all the progress of the project and will function like the classical “main branch” 
• Feature Branch: Every time a new feature with large codebase has to be developed, it will be done so locally. Once finished, the feature will be merged with the Development Branch after testing.

Version update guidelines:
·Nomenclature: 
	(Version) Summary_of_the_performed_changes 
	(Example: 0.0.1.7 Collision added ) 
A brief description about the changes must be submitted with the commit. 
The following nomenclature has to be followed when updating the version in a commit: 0.1.2.3 
-Game Finished.
-Major Update (big progress or big feature implemented).
-Minor Update (minor changes).
-Solved bug.

In case the current version is a release one, the nomenclature goes as follows: x.x.x.x-release (without a description in the title). 
·Feature testing: 
Every time a feature is supposedly completed it will have to be tested: 
• Locally: the feature must work by itself. 
• Post-merge: once the feature has been pushed to the development branch, it must be tested again in case someone did a feature push before the new feature was added. 
Every bug discovered in the Development Branch will be posted in the corresponding tab in HacknPlan following the guidelines detailed in the bug report document.

Release politics and schedule 
-Releases will follow the same nomenclature as commits, with the release termination instead of debug. 
-Releases will be done once a week (Saturday or Sunday), and it will be used to test the game properly in release mode. 
Target hardware:
CPU: Intel core i7 form the 7 generation.
GPU: MSI GeForce GTX 1050 Ti 4GB.
RAM: 8 GB DDR3.
Free disk space: Less than 1 GB.
OS: Windows 10.


Performance budget:
The game must run at 60 fps.
Game must need less than 1 GB of RAM in runtime.
External libraries:
SDL 2.0 (Simple Directmedia Layer):
-Charging textures.
-Charging fonts.
-Handle Audio.
-Window.
-Render.
C++ standard library headers:
	-Containers.
Pugixml:
	-XML processing.
Brofiller:
	-Performance test.

External tools:
Visual Studio Community 2019.
Tiled.
Photoshop.
	