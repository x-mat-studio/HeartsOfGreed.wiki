In this section we are going to define the Art Bible of our video game. It will determine the art style and describe every aspect of the game in terms of what it will look like. It will also help to understand which direction the art takes in order to choose new assets or interface elements that aren’t implemented yet. It is worth to mention that this guide might change during the development of the video game because of possible new ideas or features of the design department.


# Index

* [**References**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#references)

* [**Art style**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#art-style)
    * [Environment](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#environment)
         * [_Buildings_](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#buildings)        
    * [Characters](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document#enemies)
         * [_Playable Characters_](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#playable-characters)
         * [_Non Playable Characters_](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#non-playable-characters-enemies)
* [**Level of detail**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#level-of-detail-lod)
* [**Camera**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#camera)
* [**Color palettes**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#color-palettes)
* [**Technical guidelines**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#technical-guidelines)
           * [Tools](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#tools)
           * [Sprite source](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#sprite-source)
* [**Spritesheet**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible#spritesheets)



# References   

From the very beginning of the project we were aiming to do a realistic and more serious art style. So titles such as “Age of Empires”, “Starcraft” or “Command and Conquer” have been some strong influences throughout the art development. 

However, the main reference and video game which we have construct all the map with is “Shadowrun Returns”, a TRPG whose art style is based on post-apocalyptic and cyberpunk vibes. 

We have had “Fallout 2” as our main reference in terms of character art to make sure the characters blended together with the “Shadowrun Returns”' art style. 

We have taken inspiration not only from games, but movies. Blade Runner(1982), Ghost in the Shell (2017) or World War Z (2013) are strong references due to the world and environment they are set in (sharing a lot of cyberpunk and post-apocalyptic elements). 

![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/ReferencesArt.png)

# Art Style

## Environment 

Following the art criteria and references mentioned before, we had to make sure our environment and world transmitted the futuristic, post apocalyptic and chaotic feeling we aimed for. So we decided to set our world in a futuristic and devastated city where the monsters have come to conquer and destroy. 

Thereby, the map tiles and buildings have all colder and darker tones to achieve the sad and serious environment we wanted. There is also many elements and factors such as destroyed walls, floor tiles and dirt all over the items that accentuate this ruinous atmosphere.

### Buildings

At the moment, we have designed our three main buildings, which we will need to achieve and defend. They all share similarities in terms of colors and items (neon lights, broken signs…).

![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/ConcepBuilds.png)

## Characters 

### Playable characters

Our playable characters are all very similar in terms of art. As we don’t have a main playable character, we have implemented five units to choose from*. The colors of all of them are very dark and brown as the map. 

| **SPRITE**  | **DESCRIPTION**  |
|---|---|
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/MaleSuited.png)  | A suited man with a white hat whose main weapon is a submachine gun.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/MaleArmorUnit.png)  | An armored man who can take big weapons such as a flamethrower and a machine gun.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/FemaleLeather.png)  | Woman with a black leather jacket that has a knife and a pistol as main weapons.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/FemaleArmorUnit.png)  | Female version of the Power armor male, can also bring flamethrower and machine gun.  |
| ![](https://github.com/x-mat-studio/HeartsOfGreed/blob/Wiki/Art%20Bible/boxer.png)  | Boxer man who will use his fists to kill  |

> *As we mentioned before, this guide can change during development and it is possible that the characters' personalities and relevancy may change due to the narrative and design department. 

### Non-playable characters (enemies)

Most of the enemies are monsters that have conquered the world. To convey the fear and repulsive feeling we have chosen monsters with odd and scary shapes. The monsters have similar colors as the characters to not be out of place. Here we list some of them. 
| **SPRITE**  |  **DESCRIPTION** |
|---|---|
|![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/Centaur.png)   | A weird abomination with six legs and two heads.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/assaultbot.png)  | A big robot that will destroy anything in its path.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/Alien.png)  | An Alien with long and thin arms and legs. Both in brown and a more grey tone.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/HumanMutant.png)  | Humans that were converted in science labs.  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/Deathclaw.png)  | A dangerous predator with huge claws that allow him to murder with ease.  |

# Level of detail (LOD)

We intend to achieve a high level of detail in our graphics as we want to make it realistic and credible. Due to the zoom in our maps, texts of signs or smaller details can be noticed. The relatively big dimension of our tiles (128x64) also help to see smaller details that otherwise we wouldn’t be able to. 

On the other hand, we have to mention some details that we have not achieved, but that we did not find essential, due to the playability of our video game. For example, the proportion between sizes of characters and buildings is not 100% realistic (we don’t consider this a major problem because most of RTS aren’t faithful to scales between buildings and units, since this helps to have better vision of them).

Having small variations between floor tiles, walls and signs makes the game’s art more unpredictable and charming and increases it's level of detail too. 

# Camera

The main camera of the game is an isometric view. Isometric view helps to represent 3D objects as 2D objects. It is also the most common view in RTS games as it provides you a huge control of the map and a global vision of everything. Isometric graphics have also gameplay advantages. For instance, compared to a purely top-down game, we have a third dimension which means new possibilities at aiming and platforming. 

The camera is faced top-down and only covers a portion of the map, meaning the player does not have all the field vision at once and that he can move the camera freely as he moves along. 

We are also aiming to implement a minimap where you can view all the field and locate yourself with ease.

# Color Palettes

In this section we are going to talk about the color swatches, hues, color saturation and why we have chosen them. First let’s take a look at the color palettes of the main buildings and characters: 

![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/ColorPalettes.png)

We can see that most of the colors are very cold and dark. Usually, these colors express sadness and negative emotions. Furthermore, they are not very colorful tones (they are low saturated, helping to emphasize the precarious environment). 

If we take in comparison the color palette of the movie Blade Runner (1982) which it is distinguished to have a cyberpunk environment we can see that it is very similar to our color palettes from “Shadowrun Returns”. The blue and purple accents of the neon lights and the darker and colder tones of the rest can be seen both in the scene shown below and some of our buildings. This is a good sign that we are achieving what we aimed for! 

![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/BladeRunnerColorPalette.png)

> Note: To extract the color palettes from the images we have used an online color palette generator, link: https://www.canva.com/colors/color-palette-generator/

# Technical Guidelines

In this section we are going to list all the software we are using in our project in terms of art. First of all, it is worth mentioning that all art files will be exported in .png format and we will be making sure to minimize their size as much as posible and avoiding void gaps between sprites. 

## Tools

* **Photoshop**: Our main art related programm, used to edit and building sprite sheets and creating concept ideas or sketches. 

* **Tiled**: Exclusively used for the creation of maps, although it is not a 100% art software, it has been really useful to envision how it will loke like once built. 

* **Paint**: As an extra tool to work with sprite sheets with ease. 

## Sprite source

Here we are going to list the main webpages where we extracted the spritesheets from.

* https://www.spriters-resource.com/
* https://itch.io/
* https://opengameart.org/

<br><br>

# Spritesheets

You can find all the spritesheets that we are going to use [HERE](https://github.com/x-mat-studio/HeartsOfGreed/tree/Wiki/Art%20Bible/SpriteSheets).
<br>

  
<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible) or the [Next Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***


