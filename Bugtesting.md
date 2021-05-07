## Fireball Explosion

Fireball initiates from Right Hand and Left Hand points. At the beginning of the development, the placement of the fireball created a lot of problems as it destroys itself when it collides with a game object. I realized that Fireball collided with player itself in a dynamic environment so I changed the code to make it avoid (does not destroy itself) the game object with the tag "Player". I also added this tag to the left hand and right hand so it won't destroy itself when initiating. It is still not working perfectly because the Maze has narrow corridors it causes quick fireball explosion and makes the fireball effect a bit weird, but I'm working on it as the feedback from the play testing arrives. 

## Monster AI Sensors

I added a sense class to give a visual perspective (ability to see) to the Monster so he can see, chase and attack the player. Instead of using ray casting which works by basically casting one line to check the target, I created a cone-shaped visual area in which the player would be visible at any point. I chose this method to make it more realistic. At first, the angle I chose was too small so Monster was not able to see the player properly. Also, I wrote the code in a way that the visibility of the player is checked in every frame per second and it caused monster to stuck in a state of FSM, not knowing what to do, since the player visibility Boolean value changing constantly. I solved the first problem by using the Gizmos extensively in testing. I increased the visibility angle. For the second problem, I changed the code to check for visibility only when entering or exiting certain states in FSM.

![Monster AI](https://imgur.com/V91Bon3.png)

## Guide AI Walking Through the Walls

I created the Maze in Blender and exported as one mesh without separating each wall. I created colliders when I imported it to Unity. It was working fine until I created the Guide (the fairy). I added nav mesh agent to the fairy and she walked through the maze and show the way to the player. However, she walked through the walls instead of walking on the maze corridors because walls are in the walkable area. Therefore, I created multiple game objects called wall and located them in the walls and edit their box colliders. Then, I made them navigation static so not walkable and it fixed the problem.