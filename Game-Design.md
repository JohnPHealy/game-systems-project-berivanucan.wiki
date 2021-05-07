# The Magician - The Maze Quest

![The Maze Banner](https://imgur.com/9vsf7bP.png)

The Magician is my Final Project which includes the Maze Quest that I will present as my Final Assignment for this class. The game is a 3D, First Person Player, Puzzle and Adventure game. The main objective is to find all the symbols that would open the door to the magical school which the player would study later on (in my final project). 

In the beginning, The Player is trapped inside a maze and to escape, she needs to find the Nordic symbols that opens their respective doors I added a familiar who will guide the player to find her way. Also, player has a light magic so she can lighten up the place. In addition, she can put the light balls in the places she visited earlier, like bread crumps, so she won't visit the same place twice. Therefore, the game will be less challenging or frustrating to find her way.

![The Maze](https://imgur.com/IC7WCXS.png)
![The Maze](https://imgur.com/Kva8pSt.png)
![Maze Door](https://imgur.com/egeJd26.png)

The game logo is an ancient Nordic symbol called Vegvisir (Viking Compass). It means that even though you don't know where to go, it doesn't mean that you are lost. At the end of the quest, player will find the secret door to the magical university where she will have her first class. 

The doors will be animated to open when the symbols arrived. To activate the door, the symbol the player uses must match the symbol on the door. Player might need to discover dead-ends of the maze to find the necessary symbols. The player might be interrupted and need to leave the symbols due to the unexcepted events, and needs to be careful while carrying the symbols to the doors since when the telekinesis is active, no other magic can be used to fight or blind the enemies. 

![The Symbol](https://imgur.com/4DByLf3.png)

The Player has three fundamental magic spells: telekinesis, light, and fireball. Telekinesis is used to pick the symbols and throw them to the walls to activate them. It can also be used to fight or dislocate enemies for a while by throwing them rocks and other objects. The light magic is used to lighten up the dark corners of the maze to find the way. It's not stationary and can be used to discover the places that the Player haven't been yet and gave her a strategic advantage over the obstacles (monsters). The fireball is used to fight with enemies/monsters.

Two Types of AI is added: 1)Buddy AI and 2)Enemy AI. After the initial testing, the pathfinding in the maze is found too difficult at times and so, I decided to add a Buddy AI (Fairy) that will guide the player along the maze. She will also find the player, by checking the distance between her, if she is ever lost and bring her to the right way again. For Enemy AI (Monster), I created a sense system from which the AI derives its vision. If the Enemy AI ever sees the player, it begins to follow, chase and finally attack her (If the player do not lose him!). 

![Monster 1](https://imgur.com/qKmxkkI.png)  ![Familiar](https://imgur.com/BBEfQTq.png)

The game use binaural sound (ASMR) to reflect on the psychology of the player and guide the player around the maze. The voice recordings will serve as a medium for the story and set the atmosphere of the game. It has a darker tone than usual magical college concepts, and will reflect on the mental status of the youth in the real life. 

### References

* Monster & Familiar - https://www.mixamo.com/#/
* Textures - https://texturehaven.com/
* Explosion SFX - https://freesound.org/people/LiamG_SFX/sounds/334234/
* Light magic SFX - https://freesound.org/people/devilqube/sounds/370362/
* Telekinesis inspiration = https://itnext.io/telekinesis-in-unity-part-4-gamedev-series-8cc110b8ab55
* NPC AI inspiration= Unity 2017 Game AI Programming, Third Edition, Ray Barrera, Aung Sithu Kyaw, Thet Naing Swe
