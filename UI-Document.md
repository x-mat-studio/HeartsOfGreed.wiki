The UI document contains the explanation of all the functionalities of the user interface, that is to say, the specification of all the possible interactions the user, in this case the player, is able to do in our game. To achieve that, we’ll use flow diagrams which will be the base from where we will work in our project, considering this is a process that requires a lot of iteration if we want to implement a usable user interface.

## Index
* [**Main menu**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#main-menu)
    * [Options](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#options)
    * [Flow Diagram](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#flow-diagram)	  

* [**In Game**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#in-game)
    * [Heroes](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#heroes)
    * [Enemies](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#enemies)
    * [Structures](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#structures)
    * [Flow diagram](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#flow-diagram-1)

* [**Pause menu**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#pause-menu)
   * [Flow diagram](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#flow-diagram-2)

* [**Font**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#font)

* [**Spritesheet**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#spritesheet)
   * [References](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#references)
     
    


## Main Menu 
The main menu is the first screen the user will interact with, composed by a background image and the following buttons:

* New Game: starts a new game.
* Continue: if there is a saved game, continue from there.
* Options: will open a menu with the variables the user can modify(music, fx,...)
* Credits: contains the information of the team and a link to our repository on github.
* Exit game: closes the game.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/MainMenu.png)

### Options
The options menu will contain settings related to the game that can be modified by the user. Essentially, there will be the music and sound volume but some other functions could be added later like fullscreen or fps cap.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/Options.png)

### Flow diagram
![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/MainMenuFlow.png)
_Main menu flow diagram_


## In game 
Since we are not recreating any game our user interface is done from scratch. However, we’ve taken references from Warhammer 40k Dawn of War 2 for the placement of the elements. As seen in the image below, on the right of the screen we’ll see our three heroes with their portrait, health bar and level. On the bottom-left corner of the screen the minimap will be placed and above it there will be our resources and a time of the day indicator.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/Game.png)

### Heroes
When you interact with one of your heroes in the game a tab with all the information related to the hero will appear on the bottom-right. There you will see a portrait of the hero, allowing to check the level and cooldown of the hero skills, health and energy bar and level of the hero.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/Player.png)

### Enemies
If you click on an enemy battalion it will open a tab on the bottom-right corner with it's information; there you will be able to check the battalion's health points and see a mugshot of the troop.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/Enemy.png)

### Structures
When interacting with structures on your base the previously mentioned tab will pop up. If the structure is a building, you will see it's health bar and a repair button. Moreover, if the selected building is the Defense Building, you can create or level up your instances. On the other hand, if the structure selected is an instance, the information tab will show it's health bar and other stats.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/Building.png)

### Flow diagram
![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/InGameFlow.png)
_In game UI flow diagram_

## Pause menu
When the pause menu on the bottom-right corner is clicked, the pause menu will open. This menu is composed by 5 buttons:
* Continue: Continues the game.
* Save Game: Saves the game in the current state.
* Load Game: Loads a game that's been saved before.
* Options: Opens the settings menu mentioned previously.
* Main Menu: Opens a pop-up window asking if you want to leave the current game. This is made this way following the principle of preventing mistakes, so the player won't leave the game by accident.

![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/Pause.png)

### Flow diagram
![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/InGamePause.png)
_In game pause menu flow diagram_

## Font
We've selected Fallout's 1 and 2 font for our user interface. Since some of our art is also from Fallout 2 it won't create disengagement between the other elements in our game.
![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/UI%20Document/font.png)

## Spritesheet
[Click Here to get the spritesheet](https://raw.githubusercontent.com/x-mat-studio/HeartsOfGreed/Wiki/UI%20Document/SpriteSheetUI.png)

### References
* Resources: <br>
https://opengameart.org/content/rpg-crafting-material-icons

* Bars: <br>
https://opengameart.org/content/health-and-mana-bars <br>
https://opengameart.org/content/progress-bars-for-gui

* Button: <br>
https://opengameart.org/content/button-for-gui

* Portraits: <br>
https://www.spriters-resource.com/pc_computer/fallout2/

<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Game-Design-Document) or the [Next Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***