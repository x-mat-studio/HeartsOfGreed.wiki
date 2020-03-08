
<p align="center">
<img src="https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/standby.gif?raw=true">
</p>

The totality of the music will come from the Fallout series (specially Fallout 1). Besides paying homage to said games, we think it's music fits perfectly with our game vision. We want to create an atmosphere in which the player feels pressure, but also intensity. For that reason, we avoid using fast-paced industrial-like songs, in favour of those with a eerie, almost ethereal-like vibe.

The challenge of said approach comes from the merging of the fast-paced action of a RTS with that atmosphere of oppression. The eeriness can be quickly lost in a myriad of npc shouting, weapon fire, UI clips... In order to prevent that, we also include audio which focus on action and aggression. This way, we can organically dance between the two to create the best possible experience for the player.

## Index

* [**Sound**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#sound)
    * [Ambience](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#ambience)
    * [Characters](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#characters)
    * [Impact](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#impact)

* [**Music**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#music)
    * [Genre](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#genre)
    * [Style](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#style)
    * [Implementation](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#implementation)
    * [Recording](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#recording)
    * [Style](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#style)
    * [Flow](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#flow)

* [**Dialogue**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#dialogue)
    * [Style](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#style-1)
    * [Types](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#types)

* [**Animations**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#animations)
    * [Heroes](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#heroes)
    * [Enemies](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#enemies)
    * [Buildings](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#buildings)

* [**References**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#references)
* [**Implementation**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#implementation)
* [**Samples**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#samples)
* [**Technical guidelines**](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#technical-guidelines)
    * [Sounds from](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Audio-Bible#all-sounds-from)



## Sound


![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/Wasteland.png)


- ### Ambience: 
We want to go back and forth between eerie and aggressive. Therefore, background music and sfx will change depending of combat status (in / out). Additionally, player can trigger “immersion sounds” by playing, such as npcs shouting “understood” once given an order.

- ### Characters: 
Most of the characters voices will come from the actual dev team! Since our game is based in a human vs alien conflict, we found it appropriate to voice the human part. Alien sounds and non-biological sounds will be taken from the fallout series.

- ### Impact: 
While it's true that we need audio to be informative, we believe that it's main purpose is to immerse the player into the game. Therefore, the overall feeling of each composition or sfx will determine it's worth in our game. For example, we will consider that if we need a voice clip saying “understood”, we will value more a clip in which the word itself is hard to understand, but it is said in an angry, cranky way, than a clip in which the information is delivered clearly but without emotion.

## Music


![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/Fallout_STCK.png)


- ### Genre: 
In order to enforce our desired ambient, we will avoid using regular genres. Instead, “musical-like” ambient sounds will appear in the majority of scores. The only exception to that rule will be combat music, which will include regular instruments (orchestral arrangement) in order to procure fast-paced stress-inducing music.

- ### Style: 
Apocalyptic sci-fi (it's been used so much in the video-game industry that it can be considered it's own style). We don't want the player to feel safe, heroic or in control of the situation. You are playing as a small panicking commando trying to survive an onslaught of aliens, and you're gonna feel like it. 

- ### Implementation: 
Background music will be always present. However, it will always be in last place of priority, below ambient sounds, player-triggered sfx or dialogue. Again, we're trying to create certain atmosphere. Therefore, music can't be blasting on the player at all times or we're gonna break it's immersion.

- ### Recording: 
All music is already recorded. If, for whatever reason, original music needs to be recorded, it will be done in Finale.

- ### Flow: 
Of course, the music needs to change according to player status. Presence of combat will trigger this change. The day-night cycle will also trigger change (we need the player to feel the night, in contrast with the day.)

## Dialogue


![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/dialogue.png)


- ### Style: 
Serious-tone. Units will reach out to the player to either confirm actions or create immersion. Since we will record this ourselves, we have total control over it. Therefore, we can make sure that the player is in the same page as it's units, emotionally speaking.

- ### Types: 
3 distinct voices, one for each hero. Once we record them, voices should reflect their personality:
<ul>
  <li>Ridosi Pullarc: Strong and determined. Devoid of humor, should reflect internal turmoil</li>
  <li>Sora Ipucdrill: Calm, secure, comforting. Should reinforce character kindness</li>
  <li>Engineer hero: Nasal voice (medical condition) with anxious tone. Should reinforce it's isolation </li>
</ul>

- ### Control: 
We distinguish between gameplay-relevant dialogue (units telling the player what to do, or confirming an action) and non-relevant ones (units addressing each other, heroes talking about their emotions / ideas). First ones will be clearly reinforced, standing out of the rest of audio. Second ones, while clear, will not eclipse all other audio queues.

## Animations


![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/anim.png)

- ### Heroes: 
actions such as moving or attacking will trigger sound. Additionally, activation of abilities will have an associated sound as well. Special circumstances (death, replenishment of life, conquering a new base, etc.) could trigger animations, and as such, will have an associated sfx.

- ### Enemies: 
Moving or attacking will randomly trigger sound. It will not be consistent, since the enemy is supposed to be great in number (20 enemies making running sound would not be a good design choice, it would be unwanted noise). Death will always trigger sound (it feels good to kill an alien. We want to reinforce that as much as possible).
 
- ### Buildings: 
Upgrading a building will trigger sound. Besides that, turrets will make sound on firing and on death, but not on “aim” or idle. This way, we don't saturate our player.


## References

![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/reference.png)


Since we're using art from fallout(1-2-3), we decided to use the audio from the same games. That way, we ensure cohesion between the two aspects. Besides that, we found the array of sfx provided by those games quite in corcondance with our needs.

## Implementation

Hierarchy of importance will mark a sound's volume. Remember, we consider immersion to be the main objective, therefore:

Heroes Sfx > Combat Related Sounds > Non-Heroes Sfx > UI > Background music

## Samples

Find everything [here ](https://github.com/x-mat-studio/Project-2/blob/Development/Proyecto2/Game/audio)

We are recording mostly every sound the characters do, but here is a taste of what er are aiming for:
To check sfx, just check the link above!

| **Character**  | **Sample Sound**  |
|---|---|
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/MaleSuited.png)  |  [Click here! ](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/man_cough.wav)|
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/MaleArmorUnit.png)  | [Click here! ](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/robot.wav)  |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/FemaleLeather.png)  | [Click here! ](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/man_grunt.wav)   |
| ![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Art%20Bible/FemaleArmorUnit.png)  | [Click here! ](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/woman_got_hit.wav)   |


## Technical guidelines

![](https://github.com/x-mat-studio/Project-2/blob/Wiki/Sound%20Bible/D-boy.png)


- Sfx / small sound clips: wav
- Music / themes: mp3
- Editing tool, if needed: Audacity
- Composing tool, if needed: Finale


### All sounds from:
 
https://www.sounds-resource.com/pc_computer/fallout3/ 

https://www.sounds-resource.com/pc_computer/fallout2/ 

https://www.sounds-resource.com/pc_computer/fallout/ 

<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/UI-Document) or the [Next Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Art-Bible).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***