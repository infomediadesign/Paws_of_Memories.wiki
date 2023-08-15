## Implementation of Mechanics

### Player
---

**Movement**

The move() function in player.cpp updates movement and animation.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/62efc7b2-6dd7-4f00-a54a-4e24021535e4)

Moving the Player works by setting a target and adjusting the player position if it isn't equal to the target.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/fe3cb7fa-73f8-44b2-98df-4df3f17efe33)

The target is set upon input.

**Important Flags**

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/be0b49aa-1aba-42b5-97d5-17caae82d70a)

_Moving Flag:_ The player can only move, when moving is false. When moving, moving is set to true.

_Animation_x Flag:_ If this flag is true, x Animation is played. This flag is set upon input.

_canMove Flag:_ This flag is important for collision. It checks if the players adjacent Rectangle colides with anything. If so, the player won't move.

_Digging Flag:_ Checks if the player is pressing CTRL. If so, the player will stand still until CTRL is no longer pressed. This makes sure, that the player can't move while digging.

_r0l1 Flag:_ This flag checks if the player is facing left or right which is important for Animation. Right = 0 Left = 1. This flag is set on input. When moving up or down the flag isn't changed.

_TwoKeysPressed Flag:_ Checks if more than one movement key is pressed. This does only relate to W, A, S, D. Ctrl is not affected by this Flag. This Flag is important to prevent bugs and specifically to prevent, that two animations can be played at once.

_roomCounter Flag_: The Level to be displayed is decided by the roomCounter. The room Counter is a variable, that is incremented by one, when a level is completed.


### Animation
---

Animation is sprite based and is animated frame by frame.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/5870e084-49c6-44e6-8a86-23861dcf50a2)

**Delay**

If an Animation needs to be delayed so it doesn't go brrrrrrrrrrrr code needs to be adjusted accordingly:

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/20fb1d0f-639e-4e53-ba73-218a0c070a01)

Declare a delay value for your animation and put it in place of "backgroundDelay". The final value of delay needs to be experimented with.

---

**Collision**

The updatePlayer() function updates the Players collision rectangle when moving.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/b27aea07-989f-44e2-bb64-f3149f5a5b01)

The players collision rectangle is set on the players position. And is one tile big. To visualize, pink = rectangle:

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/094970c7-cfba-48ad-b219-a585b679dc7c)

The players adjacent rectangle is set upon input. The adjacent rectangle is one tile in front of the player. In front of the player = The player + one tile into the direction they are moving.

**Player Interactions with other Objects**

The PlayerInteractions() function lets the player interact with other objects.
![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/0c4bbcc3-c3b9-40d0-9593-a3ba556dc030)

The function first checks, if player lives are higher than 0, if so, updatePlayer() is executed.
If the player's and an object's collsion Rectangle collide, the object ist destoyed / collected ( for Dirt and Memories).

**Player Interaction with adjacent Spaces**

For Digging and Grabbing the player's adjacent Rectangle is checked.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/a42ffa8c-5a8a-4d5d-8ea4-c2e27734faca)

Dirt and Memories can thus be collected or destroyed from an adjacent space.

The canPlayerMove() function checks, if an adjacent space has an object, that the player can not move through (i.e. boulders and walls).

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/95b9132b-5f3e-42b6-8bde-ff57f2733f56)

The function checks if the players adjacent Rectangle collides with any Rectangle of such object. If so, the canMove flag is set to false. Otherwise, the canMove flag is set to true.

Hub Collision is hard coded.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/d178bf26-e718-4bfc-85f2-103e64568c48)

To determine aprox. pixel coordinates use https://pixspy.com/

### Boulder
---

The updateBoulder() function sets the boulders collision Rectangle and it's adjacent Rectangle depending on which direction the boulder should fall.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/4108cb4d-c4ef-43e7-ad24-45219da8658b)

**Movement**

The fall() function makes the boulder move in the right direction.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/f7ecb7db-08c8-46f0-98c7-26ee883e0084)

The direction enum communicates which direction the boulder should fall.

Upon generation, the boulder is assigned coordinates as well as an enum value (dir).

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/ae8c867d-f622-40d8-a13f-f9ba7ff18fa6)


**Collision**

The boulderFall() function checks if the boulder is able to move. If so, fall() is executed.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/963f2ce0-4d95-4fa6-b4b9-1b70bddc09b6)

The boulder checks for any object in it's way (depending on it's direction). If nothing is in the way, the boulder moves. The boulder can not fall through Boulders, Dirt, Memories and Walls. It can currently fall through the player, killing them.

### Memories
---

**Collection**

Memory Collection is described in Player Interactions. Otherwhise, they just exist and interact with other objects.

### Doors (Room transition)
---
**Room transfer**

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/662c20e6-5593-4da8-aa96-a511876fe219)

The loop checks, if room transfer conditions are fulfilled. 
- All memories collected 
- Player colides with the door

If so, the roomCounter flag is incremented by one, then the generateMap() function is called.

**Collision**
Player-Door collision is important because, if room transition conditions are not fullfilled, the player can move ot of the map.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/ce02727f-34b0-4226-b543-dae11b770abf)

In this process, the function checks for all door objects whether their collision rectangles intersect with the player's adjacent rectangle. Additionally, the function verifies that the collected memories do not have the same quantity as the entirety of all memory objects. If this condition is met, the player is not allowed to move.

### Gallery
---

Inside the Gallery, the galControls() function handles the player Input and sets a galCounter. The currentFrame is set to 0 upon input, so the flipping pages animation can be played with every input.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/964a8bfa-0a99-4caf-b81b-7a0367729c1e)

The drawGallery() function then displays a corresponding Animation depending on the galCounter. The function also checks if a Core Memory has been unlocked. If not, the image is not displayed.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/ccd06ca5-3b40-4980-833f-652de32b53ee)

Example:

Case 0, unlocked Memory

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/70709281-339f-445d-86ea-e206ae513d37)

Case 1, not unlocked Memory

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/3e55e001-05a9-4cda-8380-7226442654b4)

The Code for Case 1 looks a little different, as the spritesheet is spread into 6 columns. This means that the position of the frame has to be claculated differently (last two lines).

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/8b676d16-050e-40b9-a695-c2231c9e996e)

To calculate the position of the row, the modulo operator is applied to the currentFrame. This results is a value between 0 and 5, representing the position in the row. A row consists of 6 frames. To determine the column of the frame, the currentFrame is divided by 6, resulting in values between 0 and 6. The decimal parts can be disregarded. A column consists of 6 frames. Thus, two values are computed for each frame, representing the position similar to a coordinate system.

### Level
---

The generateMap() function generates an Array, which is imported from Tiled and then generates the map. Every value is an object.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/7a1b377a-732d-4e66-942f-a80fd3ee8485)

The drawLevel() function sets the corresponding graphics.

The clearLevel() function deletes all objects except for the player.

The levelData() function contains an array that has all levels stored inside.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/b2d8b9b1-037e-4257-9d4a-f949f40e8dca)

---
List of current TileIds:
- tileId 1 - 4, tileId 8 - 10, tileId 15 -18, tileId 22 - 24 are Dirt
There are so many because any time dirt is located next to another object it receives a new tileId. Which dirt should be displayed is done by finalDirtTexture()

- tileId 20 is currently used for empty spaces and the player,
This causes problems because the player does not spawn in one designated place. 

- tileId 12 is memories.

- tileId 29 - 32 are Boulders
  29= blue
  30 = pink
  31 = yellow
  32 = orange

- tileId 6 is enemies. Enemies are currently used for testing bars.

- tileId 26,27 & tileId 33-35 are bars. Vertical and horizontal bars are yet to be differentiated. 


---

The createLevel() function assigsn TileId's to objects in out code.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/3c70e2ef-6cd3-4229-8bc5-0078a3aa59c2)

The generateMap() function castst clearLevel(), which removes all objects except for the player. Then it picks a Level from the levelData()-Array and generates it.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/6ef8e64e-4eb9-46cc-8c85-0af676801cdc)

The Draw() function decides, if the level should be drawn or the menu.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/0cb45004-a11c-4851-98ce-1482c0bc5645)

As we have dirt textures that behave differently if there are other dirt textures next to them, we need a function that checks the dirt's adjacent spaces and adjusts the dirt texture. That's what the finalDirtTexture() function does.


### Menu
---

The function drawMenu() displays the menu.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/43261816-d487-49bf-bfb2-568f64ca8128)

menuControls() allows the player to navigate the menu.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/c43a55ba-9edf-426d-bb97-56a6d7013aa9)

This works by setting a counter. pressing W adds to the counter, pressing S takes away from it.

### Game Over
---
If the player seizes to be active, which happens when player.live = 0 and the death animation has finished playing, the Game Over screen is displayed (display 4). The code is in the Update() function of GameScreen.

The gameOverControls() function lets the player either restart the Level or return to main menu.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/9ef63b40-c5e2-42c3-a6df-c751244d0f70)

It is important to set the hotbarLoaded flag to false, beacause otherwhise it will be scuffed.

Drawing happens in the drawGameOver() function.

![image](https://github.com/infomediadesign/Paws_of_Memories/assets/126558391/0b39fdba-b0f3-425a-b0e8-80272ebbbb77)

