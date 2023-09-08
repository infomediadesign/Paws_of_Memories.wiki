![Logo_Cloud_Stars](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e1ab89f3-70ce-4ef1-bc79-695ba7ea25a1)

# **Paws of Memories**

Welcome to the Game Deisgn Document of our game _Paws of Memories_. It is a reinterpretation of the classic arcade game Boulder Dash and deals with the theme of "remembering" and "memories".

**Project Members:**

* Diana Dell: Lead Art
* Konstantin Meyer: Lead Programming
* Tabea Lunze: Lead Game Design, Management & Art
* Nicole Schaffner: Programming & Art
* Szabolcs Szilagyi: Art, Programming & Sound
* Till Reske: Programming & Game Design

# 1. Gerneal Information

Skillfully navigating past moving thought bubbles and negative memory ghosts, a mystical cat traverses the confused mind of her dying friend. Haunted by unprocessed, traumatic memories, her mission is to collect precious memories to remind the old woman one last time of only the most beautiful moments of her life.

## 1.1 Vision Statement

Paws of Memories is a comfort game in side view. As a mystical cat, the player's goal is to search the ghost of an old, dying woman for her most beautiful life memories and solve various riddles in the process. The music, artwork and topic create a melancholic, touching atmosphere and build up an emotional connection between the player, the story and the characters.
## 1.2 Core Mechanics

general:
- The player can move vertically and horizonally
- [polaroids](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#46-polaroids) must be collected
- all objects including the player funktion as blockades (if they are not killed or killing)
- Clouds can be digged
- player can dig by walking on clouds (or Polaroids), or by mining them from one tile away
- falling bubbles kill the player on contact
- [Enemies](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#44-enemies) kill the player on contact
- _horizonal [bars](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#452-bars) can be moved horrizontally by the curser_
- _vertical bars can be moved vertically by the curser_

additional:
- _[bubbles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#451-bubbles) fall in 4 direction (depending on typ) when they arn´t blocked_
- orange Enemies can be destroyed by bubbles and drop two polaroids
- _pink Enemies are immoratl and transform into orange Enemies when consuming polaroids_

All mechanics that are not present in Boulder Dash are written in _italics_.

## 1.5 Rules

- in order to complete a room all polaroids must be collected
- a level is completed after its 3. room
- a room or level has to be completed before progressing to the next one
- The player cannot go beyond the [demarcated area](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#324-ingame-screen)
- if stuck or killed the player has the oportunity to restart the room
- when leaving the game all progress is deleted
- after finishing level 3.3 the game is won but the player can return to all Level (except the tutorial)
- when leaving a level (by going to the start menu), the room progress is deleted

## 1.3 Story

The game is about a woman and her Mystic Cat who have spent their lives together as best friends and have always been there for another. Now that the old woman is dying, the cat wants to do her one last favour and remind her of her core memories. To do this, she uses her abilities and fights her way through her friend's chaotic mind. 

## 1.4 Setting

The game takes place in a cloud-covered dream world, which is supposed to represent the woman's memory centre. In addition, there is the general mind of the woman in the form of a country house and various areas of the personality centre, which are represented as bedrooms.

In addition to the mind of the old woman, there is also reality, which takes place in the woman's real home.

## 1.6 Game Flow

### 1.6.1 Dynamics

The motivation to continue playing the game lies in the emotions that the game conveys. The music, colours and background story create an atmosphere that gives the player a warm, slightly melancholic feeling. In addition, the mementos that are gradually found give the incentive to find out more about the background story of the characters.

### 1.6.2 Pacing

As Paws of Memories is a comfort game, the pace of the game is rather slow. It is more about engaging with the atmosphere and backstory of the characters than thrills. Nevertheless, the game does get a little faster and more exciting in phases with enemies, creating a balanced speed. There is no limiting time.

### 1.6.3 Interaction rate

The player can use W, A, S, D to move around a delimited area. The player can interact with coulds and polaroids activly and with Bubbles and enemies passivly. The bars are special because they are moved by the curser. For detailed informationen reed [chapter 4.](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#4-game-elements-and-mechanics)

### 1.6.4 Symetry

The only opposing parties to the player are the Bubbles and the Enemies. The bubbles are more like traps than opponents. These two can prevent the player from winning the game and kill him. However, they do not have the same preconditions as the player, as I will show below:

Player:
- free movement on unoccupied tiles
- free decision about actions
- Possibility to interact with objects blocking the way

Enemies:
- systematic movement on unoccupied tiles (counter-clockwise), if not blocked
- no decision-making power over movement or interaction
- no interaction with objects (except polaroids)

More detailed information in [4.4 Enemies](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#44-enemies).

[Bubbles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#451-bubbles):
- "fall" in one of the 4 cardinal directions (depending on the type) if not blocked
- no possibility of interaction

Accordingly, _Paw of Memories_ has aspacts of an asymmetrical game. However, since all actions of the opponents have to be triggered by the player and they do not actively react to the player's actions, but at best passively kill him, one **cannot really speak of an asymmetrical game** at all.

## 1.7 Player information

### 1.7.1 Target groups

_"Paws of Memories"_ is a comfort game with a calm and slow gameplay but rather complex puzzles. Our game focuses on emotional support and the rediscovery of feelings of happiness and the joy of life. However, our main target groups can be limited to the following: **young adults, comfort gamers and grieving people**. A little playtesting revealed that the game is very difficult for puzzle novices. Therefore, we limit our target group to **experienced puzzle players**. Puzzle newcomers can also play the game, but they must have fun solving difficult problems.

Nowadays, many ** young adults** have a lot of stress due to school, university, job, being self-employed and more, which mixed with other social experiences can make for tense nerves. In this context, our game is meant to help people relax and help them remember the enjoyable experiences in their lives.

For **Comfort Gamers**, the rationale is similar. Our game is a comfort game, which naturally appeals to comfort gamers. In addition, the gameplay is rather slow and there is no game-over condition. Through the music, the artwork and the theme, the game is more about puzzling out riddles and exploring the story than it is about showing off one's skills.

For **grieving people**, the focus is on the atmosphere as well as the story of the game. The game is about recovering beautiful core memories, which appeals to grieving people. While the setting is rather dark and melancholic, which is consistent with the current mood of grieving people, it is also meant to be symbolic.

### 1.7.2 Intended goals and scope

**scope:**

- 4 Levels with 3 Rooms (12 Level in total)
- a Hub which connects all levels and serves as a safe space
- 3 polished Artworks of the backstory of the game (gallery pictures)
- a gallery in which the artworks can be seen
- one intro and outro for storytelling and emotional deepness of the game
- iconic ingame and menu music

**Intended impact:**

Every phase of life has its ups and downs. There are beautiful and also bad memories in life. The question is how you deal with them. In the end, it is the people you could rely on and the most beautiful memories you remember.

# 2. World

## 2.2 Lore

Paws of Memories is set in a world that is close to reality. The only difference is the existence of mystical, spititual beings, such as the player character.

Through their special abilities, the thought world of humans becomes an accessible environment that differs dramatically from reality.  This thought world takes on a different form depending on the person and is therefore very individual. Overall, however, it can be said that it always consists of a kind of **centre**, which is connected to the **personality centre** of the mind. Connected to this are the **memory centres**. The cat can move in this environment, but must play according to the rules of the person to whom the spirit belongs.

Furthermore, the cat can only interact with memories that already exist or help the human to forget them. Major changes of the mind are not possible. These mystical beings are merely immortal, supportive companions.

## 2.1 Setting

**Reality** is represented in the [intro](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#322-intro) and [outro](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#3211-outro) and can be derived from the hub and the Polaroids. This is an idyllic world, but relatively similar to the real world. It takes place in a large country house in a picturesque landscape with meadows, forests and beautiful sunsets. The house is far away from other houses and therefore has a certain tranquillity. The interior of the house can also be seen ingame. It is a stately wooden house that is comfortably furnished. Since the woman is already old, her bedroom is relatively pragmatic, but still comfortably furnished. Due to the woman's poor health, there is medical equipment in the room.

**[The hub](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#3210-hub)** of the dream world is based on reality. However, it has some small differences. It represents the interior of the woman's country house, but it has more than just a bedroom. The dream world has a separate bedroom for each phase of a woman's life phases, which is furnished according to the characteristics of the respective phases.

The woman's **memory centre** is very different from reality. It can be described as a kind of [cloud castle](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#324-ingame-screen) in the night sky, because the barriers of the different levels look like old stone walls. All the contents of this world are not quite tangible and somehow fleeting. Just as thoughts and the mind are. Inside the memory centre, the player feels as if he is gliding through the sparkling night sky on a cloud, watching the colourful play of soap bubbles. Even the enemies are small, glowing flames that look more cuddly than evil.

## 2.3 Story

The story of the game "Paws of Memories" is about the relationship and life of a dying old woman and a magical cat.

One day, a kind-hearted, benevolent girl rescued a helpless, mysterious cat from the forest and took it in. However, the cat was by no means a normal street cat, but rather an ancient, magical spirit creature with the ability to guide people's spirits and influence their memories. Full of gratitude, the cat stayed with the woman and accompanied her. They shared many wonderful memories and took each other to their hearts. But as life would have it, the old woman's time was slowly coming to an end. When she was dying after a fulfilled life, the not-so-normal cat decided to help her old friend on the last metres to paradise and to remind her of all the beautiful things of her long life.

Now arrived in the present of the game, the cat uses her abilities to enter the old woman's mind and uncover and piece together long-forgotten, beautiful memories. She navigates around trivial memories and avoids contact with negative and traumatic memories to remind her old friend only of the beauty of her life.

On her mission, the cat meets the younger personalities of the woman, shares beautiful memories with them and learns a lot about human life with its ups and downs. The mystical creature learns how exhausting adulthood can be and how much ballast young people actually carry around with them. In addition to collecting the beautiful memories, she also manages to process many negative and even traumatic memories by listening to the woman's experiences and diligently applying her lessons.

After completing her mission and gathering all the beautiful memories together, the two old friends say goodbye and the woman embarks on her journey to the afterlife.

## 2.4 Character

### 2.4.1 Cat

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/385c5337-c1d3-4a17-86ee-8a8f07366cb0)

The [player character](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#42-main-character) is a mystical, **spiritual cat** of unknown origin. In the world of _Paws of Memories_, she is by no means the only one of these beings, but she is the only one in the game. She is immortal, kind, caring and benevolent. You could describe the cat as a **loyal friend**. In addition, in keeping with her personality, she has the ability to enter people's minds and **manipulate their memories**. However, to the extent that she can remind humans of fond, forgotten memories, or help them work through bad memories.

She doesn't know too much about human life because she hasn't been in this world that long. In her time with the woman, she has learned so much about the beauty of human life that she is endlessly grateful to the woman for these memories. She stayed with her friend until the end and never left her alone.

### 2.4.2 Woman

The woman is an incredibly loving and righteous personality. She has always been very close to nature, fond of animals and fascinated by the mystical. Maybe that's why she found the little kitten in the forest. She lives a normal life, not particularly rich, not particularly poor, but she has never been able to find a partner. Nevertheless, she lived a full, long life with her little mystical companion as her best friend.

There are 3 different phases of the woman, which also have different worries and problems:

**teen**

![CloseupTalking_Colorful](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/f15141a3-252b-476a-8d38-b804646b5446)

The woman in her teenage form is incredibly energetic and creative. She loves life, nature and all the endless possibilities of this world. She is outdoors a lot and plays in the forest. Nevertheless, she is sometimes very sad and melancholic. Apparently things have happened in her life that have left their mark on her. However, she does not want to talk about it, the memories are too painful.

**adult**

![CloseupTalking_Colorful](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/11a2f5e6-3c0c-433c-b77f-88ce5cc1888b)

The adult woman has overcome the melancholy of her childhood. She is ambitious, determined and successful. But success has its toll. Often the woman is stressed and doubts her own abilities.

**old age**

![CloseupTalking_Colorful](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/1d18c6f0-8bfe-407a-b3b0-2f9054d38d09)

In old age, the woman is content. She had a wonderful life and has no regrets. She enjoys the sunsets with her cat and the house she has earned. Sometimes she feels alone, but she is incredibly grateful for her little animal companion.

# 3. Game states

## 3.1 Game state diagram

The following diagram shows the global game state. It illustrates how to progress or navigate in the game and how the game operates.

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

![global_game_state](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/1b422348-cfd5-48bd-9f08-9f6af9ffb52f)

## 3.2 Screens

Further art-specific information can be found in Chapter [ 4. Backgrounds and Scenes](https://github.com/infomediadesign/Paws_of_Memories/wiki/Art-Styleguide#4-backgrounds-and-scenes) in the Stylguide.

### 3.2.1 Start screen
The start screen is an animated image of the landscape around the country house in the evening sun. There is a small breeze and an empty swing sways slightly. The scenery and the accompanying music are intended to set the player in the melancholic, calming mood of the game.

![Start_Screen_black_background](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/79a1fe49-3035-4665-81c4-ae047a2e5bcd)

The player can watch/listen to the image and the music for as long as he or she likes. When he presses "Space", the camera moves up into the evening sky and the screen is changed.

![Start_Screen_switch_animation](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/c416a76f-c2fd-4254-aa74-6768ddc68987)

### 3.2.2 Intro

![intro](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/629e1ad4-f501-41c6-a24e-286a507153a1)

When the player starts the game for the first time he gets to experience the intro. It serves as an introduction to the story, the emotional connection of the player with the theme and the legitimation of the mission. 

In addition, with this very sad introduction, it already puts the player in the right mood to play the game and to be emotionally drawn into the story.

More detailed information can be found under the chapter ["Intro"](https://github.com/infomediadesign/Paws_of_Memories/wiki/Art-Styleguide/_edit#intro-196-frames) in the style guide.

### 3.2.3 Start menu

The transition animation from the start screen makes the start menu look as if it is hovering just above the house in the evening sky. The player gets the feeling of diving further into the night sky. This already introduces the theme of the night sky in the level.

In the menu, the player can choose between "Start Game", "Gallery" and "Exit Game". The navigation is illustrated above in the [global game state diagram](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#31-game-state-diagram).

<img width="672" alt="start menu buttons" src="https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/69090845-9203-4c1e-a802-a15278f79aec">

### 3.2.4 Ingame screen

The ingame screen consists of three parts: the background, the actual level and the hotbar.

The **background** keeps to the theme of the night sky, which is introduced by the start screens. It consists of a dark blue to purple night sky with some animated twinkling stars. There is no moon, as this would distract from the level content.

![ingame background](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/c33e93d8-7a9c-4adf-af32-06e4e8ccd982)

The actual **level overlay** is 20x10 tiles and contains different types of tiles. However, each level has a barrier of 1 tile walls around the edges. This leads to a reduction of the level size to 18x8 tiles. The different types of tiles used can be found in chapter [4.5 Tiles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#45-tiles). However, all levels have in common that they have an entrance and an exit, as well as a spwanpoint for the character.

Here as an example [Level 1.1](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#54-level-1).

<img width="673" alt="ingame" src="https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/853e11ec-a087-4ff1-a53e-1e4c87d3fca6">

The **hotbar** also consists of several parts. In the upper right-hand corner there is a display showing the number of Polaroids already collected and those still to be collected, which level you are in out of how many levels, and the room you are in. In the centre above the level overlay is the name of the game and in the left corner, from level 1.1 onwards, there is a compass for better understanding of the bubbles. (The FPS number as shown in the screenshot is not visible in the final level).

### 3.2.5 Pause menu

The pause menu is an overlay to the ingame screen. It covers the centre of the ingame screen with a square label, on the upper right corner of which sits an animated cat looking into the level. In the menu you can choose between "Resume", "Gallery" and "Menu". (The navigation is illustrated in the [global game state diagram](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#31-game-state-diagram).) If the player is in the pause menu, the **level is frozen** in the background.

<img width="671" alt="pause menu" src="https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/02e236ed-430c-465f-a4bb-58b098027592">

### 3.2.6 Death screen

When the player dies, the death animation is played and then the death screen is displayed. It consists of the same background as the ingame screen and a menu with the heading "Game Over". Overall, the player should not be frustrated or stressed by the death in the level. That is why the music and the images of the scarfing cat in the death screen are kept in a calm mood. It's about puzzling and not about winning. Death is not so bad ...

The player can now choose between "Restart Game" and "Menu". (Navigation in the [game state diagram](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#31-game-state-diagram))

<img width="673" alt="death screen" src="https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/26ff54a9-6ce6-4d41-a103-92660e07f220">

### 3.2.7 Room transit screen

Within the Level the differnet rooms are connected but still seperated through doors. Therefore, leaving one room results in loading the next one. During the loading process, the level transit screen is displayed. It consists of two archways floating in the night sky. An animation is played depicting cat paws running from one archway to the other and thus into the entrance door of the next level. This reinforces the player's feeling that he really has to fight his way through a labyrinth of interconnected rooms. 

![Sprite-0001](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/3d99bf16-45f4-4480-ab3e-9604b8a677b2)

When finishing the last room of a level and going through the exit door the player gets teleported into the Hub again.

### 3.2.8 Gallery

The Gallery is a place where you can view all the [Polaroid pictures](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#462-gallery-pictures) you have collected. Since Polaroid pictures give input about the background story of the game and the characters, the Gallery allows the player to dive deeper into the game and possibly build a stronger bond with the characters. In addition, the gallery serves as a kind of reward, as it shows the achievements (Polaroids) of the completed levels.

The Gallery is presented in the form of a photo book in which the Polaroids are glued. The pages as well as the photos are slightly yellowed, which can be explained by the long time period in which the photos were taken.

![Erinnerung1](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/aa53bafb-d0bd-45b8-bac4-435c1d70b785)

The Gallery can be accessed from different screens. You can access the Gallery from the Start menu, the Hub and the Pause menu. When you leave the Gallery, you return to the specific screens. Within the gallery, you navigate with A, D or <, >. (Navigation illustrated in the [global game state diagram](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#31-game-state-diagram))

### 3.2.9 Glue-in Screen

The glue-in screen is always played after completing the third room of a level (except in the tutorial). It is more of an animation in which the Polaroid won is glued into the gallery. However, this screen does not remain open for long. Therefore, the player doesn't have much time to look at the picture and is tempted to look in the gallery to find out more about the entirety of Stroy. 

![Erinnerung3BuchOffen](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/489f629e-c377-4d12-8d5b-80cdbce8db7d)

In level 1 and 2, the player is automatically redirected to the hub after the animation is completed. In level 3, however, the [outro](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#3211-outro) is played afterwards because the game has been completed.

### 3.2.10 Hub

After each completed level, the player spawns in the centre of the hub. The hub serves as a transitional space between the different levels. In the hub there are 3 doors with the inscriptions Level I -III and a photo book as the entrance to the [gallery](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#328-gallery).

The hub represents the interior of the woman's country house and the story rooms represent her bedroom for the different phases of her life. The representation as a house is meant to reinforce the feeling of peace, safety and comfort that a home provides. The player should feel at home.

![hub1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e78af489-4af4-4232-b83d-61026ad93c4a)

Behind the doors are the story rooms of the different levels. In these, the player is told more about the story by [NPCs](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) from the various phases of the old woman's life. In addition, they can be used to enter the respective level.

![raum1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/afc4bc85-6198-4974-aa7f-8587cd98d7e0)
![raum2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/c0fa1e2a-ba17-4c9f-bb57-14f6ba525922)
![raum 3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/be4d9935-8a67-4273-89bc-9ea9cf07673c)

### 3.2.11 Outro

![outro](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/4c622de0-6a26-49ac-b708-ac224236ed0a)

The outro concludes the story of the game. The cat has mastered the mission and the woman can die peacefully. Ideally, the game has touched the player that emotionally that he starts to cry at the outro, or at least feels melancoly mixed with peacefull happiness.

More detailed information can be found under the chapter ["Outro"](https://github.com/infomediadesign/Paws_of_Memories/wiki/Art-Styleguide/_edit#outro-360-frames) in the style guide.

# 4. Game elements and mechanics

## 4.1 Controls

![Controlls](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/0456f48e-c3fd-436b-ae61-44b655ce2625)

## 4.2 Main character

The player plays the little cat and companion of the woman. 

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/385c5337-c1d3-4a17-86ee-8a8f07366cb0)

### 4.2.1 State diagram

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

**Movement:**

![HK_movement](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/0a8ba80a-c054-4146-a85e-15612d2cb382)

The movement of the main character is divided into 3 states:
- One is a static state in which no controls are pressed and the character is in a loop of idle animation
- As well as 2 dynamic states, in which he either simply runs and removes or collects objects, or removes or collects objects within one tile

From all these states it is possible for the character to collect polaroids. However, this does not change the movement state of the player. The special feature here is the static state, as this can only happen if an enemy dies in the player's range and the dropped Polaroids have no other option than to spawn directly on the player.

**Life cycle:**

![HK_lifecircle](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/13597d10-17b6-43b0-b232-14cb68db6ca9)

The player character can be killed by falling bubbles of any kind and contact with enemies. This is possible from all movement states and leads to a reset of the level. This diagram refers to the movement diagram above. 

### 4.2.2 Mechanics

- can run horizontally and vertically
- can´t pass through walls, bars and bubbles
- can interact with polaroids and clouds by walking on them or from one tile distance (digging/collecting)
- dies on contact with falling bubbles or enemies

## 4.3 NPCs

![idle sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/6ca1d955-49a0-414f-9c90-8b284b340fe0)
![idle sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/de00800f-45f3-4b7c-a45c-4ebbf956c97d)
![idle sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/87f4aa30-8d6d-4fc1-8cb9-1b74d10daf52)

There are three different types of [NPCs](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#242-woman): **the old woman, the adult and the teenager**. 

NPCs are located in the **story rooms** of the chapters. They sometimes speak to the player when he enters the room or wait until he interacts with them. They give the player useful hints about the gameplay and the [backstory](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#23-story).

Before level 1, the NPC of the old woman also gives the player an **item** that he can use for navigation.

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

![NPC](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/adb22904-7fcf-496f-b64a-70ea29b4578e)

## 4.4 Enemies

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/234f841a-4073-4f8d-a494-28b5ab28f30a)
![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/01cbcea6-6a42-45e9-80cb-3065ea9dcc64)

Besides the beautiful memories in life (Polaroids), there are of course also not so beautiful or even traumatic memories. These are part of life and are represented in this game in the form of orange and pink ghosts. 

The aim of the game is firstly not to remind the woman of the negative memories, i.e. not to touch the enemies, and secondly to help her overcome these negative memories so that she can make peace with them. Overcoming the memories, i.e. defeating the enemies, is different for the two ghosts. 

The orange ghost can be defeated with falling bubbles. In real life, negative experiences can be overcome by distraction with trivial things and the new perspective created by the distance. The mechanic of killing the enemies with bubbles alludes to this method.

Pink ghosts are traumatic memories. They cannot be overcome simply by distraction. These memories have to be dealt with more deeply. Sometimes you manage to put the sad memories into perspective with beautiful memories, even if it is only the achievement of finally being able to come to deal with them. It works similarly in our game. The pink ghosts first have to collect Polaroids in order to transform into orange enemies and thus become defeatable.

### 4.4.1 Types and mechanics
There are two diefferent types of enemies: the orange and the pink ghost. Both represent bad memories and kill the player when touching him. 

**orange ghost**

mechanics:

- can´t pass clouds, walls, bars, bubbles, collectibles
- can be killed by falling bubbles
- drops two collectibles randomly in the 9 surrounding unoccupied tiles when dead

movement:

- moves counterclockwise through unoccupied tiles along occupied tiles
- moves horizontally and vertically
- moves slower than the player

**pink ghost**

mechanics:

- can´t pass clouds, walls, bars, bubbles
- cannot be killed
- can eat collectibles and transforms into an orange ghost

movement:

- moves counterclockwise through unoccupied tiles along occupied tiles
- moves horizontally and vertically
- moves as fast as the player

### 4.4.2 State diagram

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

**Orange Ghost:**

![gEnemy](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/d19dd9cc-ae53-4f32-9d4f-9d37e6fa21ec)

**Pink Ghost:**

![lEnemy](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/31c5c70f-3021-4a95-bfab-b3216623e3c4)

## 4.5 Tiles

There are some different types of tiles with different mechanics. This chapter lists the narrative and game design technical information. Art-specific information can be found in chapter [3. Puzzle-items and -objects](https://github.com/infomediadesign/Paws_of_Memories/wiki/Art-Styleguide/_edit#3-puzzle-items-and--objects) in the style guide.

### 4.5.1 Bubbles

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/3569260c-856f-4454-84cf-864510f43e4e)

Bubbles are trivial, distracting memories. They float around and have no real relevance for the mind. Therefore, they only disturb the cat on her mission. If she's prepared for them and touches them, she can simply decide not to collect them, but if the bubbles fall unexpectedly on the cat, they confuse her so much that she can't complete her mission. In the game, this means that the player can touch the static bubbles but will be killed by them when they fall.

**Types**

There are 4 different types of bubbles: one for each cardinal direction. Apart from the direction they fall, the only difference between the types is their appearance. The types can be distinguished by their colour and the position of the reflection. Before the beginning of level 1, when you are confronted with all the types, an NPC gives the player a compass, which assigns the colours to the cardinal directions. This serves as a cheat sheet if the correlation is forgotten.

![compass](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/68a70af0-0430-4d58-a392-237d3aaa7d50)

**Mechanics:**
- are static when bocked with wall, polaroid or cloud
- player und enemies are no blockade
- are harmless when static
- fall in spezific direction when not blocked until they are blocked again
- kill player and enemies on contact in falling state

**state diagram**

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

![bubble](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/52e63ea6-88da-4e0e-93a4-e999d384e568)

### 4.5.2 bars

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/9edc396c-28f1-46fc-808f-af94f2963d1e)

Bars are space-occupying, unnecessary clutter in the mind. They block access to the really important memories and cannot be removed. You can try to move them back and forth and use them for your own advantage, but they will always remain an annoying and complicating obstacle.

**Mechanics**

- can be moved in the direction they head by the curser (horrizontal or vertical)
- They serve as a blockade for all moving objects
- they can block each other
- they are blocked by all occupied tiles
- they cannot be dismantled or collected
- if you release them with the mouse pointer, they remain in that place

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

![bars](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/60f7a738-c603-432f-b9fe-d3b17e9002de)

### 4.5.3 Walls

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/fc639807-1755-472b-a8ec-fee9d160de6d)

Walls form impenetrable tiles to delimit the playing field, or the blocade in puzzles.

### 4.5.4 Clouds

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/fcc0777b-5e25-4631-9f49-2ebeba3f9cf3)

Clouds form the degradable filling material in the level. They can only be mined by the player and block any objects in their existing state.

![clouds](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/a42323f7-5633-45ec-9d88-9016452f1987)

## 4.6 Polaroids

Collecting the Polaroids is the overall goal of the game. There are two objects called Polaroids: the ingame collectibles and the gallery pictures. Actually, the ingame collectibles are just many small pieces of the individual gallery pictures. Therefore there are many ingame collectibles in the rooms but only one gallery picture per level. (There are neither in the tutorial).

### 4.6.1 Collectibles ingame

![sprite](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/842d7b91-b117-4c79-a3be-da36406fbec0)

The collectibles ingame can be found in almost all rooms (the exact number can be found in the [beatcharts](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#542-beatchart)). Either they are already lying around somewhere, or they have to be obtained by killing orange enemies. They can be collected by the player as well as by pink enemies. They are necessary to complete the level and open the door to the next room (with the exception of the turorial).

Collectibles represent the beautiful memories the cat wants to remind the woman of. They are represented as small yellowed Polaroids to illustrate the nostalgic value of these "old" photos/memories.

**Mechanics:**

- must be collected to complete the room
- can be collected by players and pink enemies
- are a blockade for bubbles, bars and orange enemies
- they can either lie around or be dropped by dead orange Enemies

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

![polaroids](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/9e16cea0-e96c-47cd-9983-5eb528cf7d6f)

### 4.6.2 Gallery Pictures

Always after the 3rd room of level 1-3 an animation is played, which shows the Gallery Polaroid won in the level. These Polaroids are always an elaborated artwork of the phase of life of the woman the level is about. For example, the first polaroids shows the old woman and the cat sitting on the veranda of the country house. 

These polaroids tell a little about the background story of the game and the life of the woman, her most important moments in life. These memories are the reason why the cat pokes around in the woman's mind.

**Level 1: old age**

![Erinnerung1](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/aa53bafb-d0bd-45b8-bac4-435c1d70b785)

The first great memory is one of the leatest. It shows the woman and the cat enjoying a sunset on the veranda of their shared house. For the woman, this passage means a happy retirement and no regerts in life.

**Level 2: adult**

![Erinnerung2](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/6a6346b7-df16-4406-bb45-af87e1f7f6f0)

The secound polaroids shows the purchase of the country house the game takes place in. This memory represents the feeling of success and fulfilled dreams in this phase of life. 

**Level 3: teenage**

![Erinnerung3](https://github.com/infomediadesign/Paws_of_Memories/assets/126563793/1c050e71-49ff-4b47-9bf8-d5df19605291)

The last polaroid pictures the first time the cat and the woman met in the middle of the forrest. This is one of her oldest and dearest memories, because on this day she found her best friend. With this memory, the game is finished and the woman can die peacefully.

# 5. Level Design

## 5.1 Level State Diagram

The core mechanic of the game is collecting the Polaroids. To do this, you have to solve the riddles in the levels, which contain a lot of other mechanics. Broken down, the game state diagram is as follows:

A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the Annex.

![level_state](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/75cb45e0-958e-4f84-a75e-b6d6f859d72a)

When the player enters a room in level 1-3, he does not yet have any Polaroids. Therefore, the door is closed. If he now tries to leave the room, he will not succeed. First, all the Polaroids in the room must be collected so that the door opens. If the player reaches the door, he can leave the room and is automatically directed to the next room or, when the level is over, teleported back to the hub.

Level 0, i.e. the tutorial, is an exception. There are no Polaroids in this level, so the level is in the HavePolaroids state from the start. The door is open and the player can leave the room after solving the puzzle. This serves as a slow introduction to the mechanics.

## 5.2 Layout

There are 4 levels (level 0-3) with 3 connected rooms each. The rooms must be mastered one after the other. The level is completed after room three. The levels can only be unlocked in ascending order, but once unlocked they can always be reached via the hub. Level 0 is an exception, which cannot be played again after completion. After completing level 3, the game ends and the outro is initiated.

### 5.2.1 Level progression and obstical design

**Progression:**

![Hub new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/ef5fe676-89d3-4e06-9afd-9a8d5f135416)

After the tutorial the Player always starts at the centre of the Game [Hub](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#3210-hub). There he can choose which door/ level he wants to enter (if the door is open). The introduction rooms of all levels are connected to the Hub and can be entered freely after completing a levle. They optain the relating [NPC](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) with which the player can talk. To start a levle the player has to go through the other door in the introduction rooms. 

![Start screen (2)](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/c3545238-a21e-4b18-8d6f-e6b9c7547b17)

When entering the Game the first time the player spawns in room 1.0 (old lady story room),where he gets some narrative input. From there he continues to the tutorial through the door of the same name. 

_Note: The difficulty values are in relation to the other levels and only serve as a guideline for the level design._

**[Tutorial:](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#53-level-0-tutorial)**
- 0.1: bar introduction (easy) -> NPC: instructions on how to manipulate bars
- 0.2: east bubble introduction (eazy)
- 0.3: fusion of bars and east bubbles (easy - medium)

After the player passes the last door of the tutorial, he gets teleported into the center of the Hub. Now he has the opportunity to explore the hub or start level I. When passing the door for level I, he finds himself inside room 1.0 yet again. But this time the tutorial door is locked and level I is open. Before entering the level he has a last smal conversation with the old lady for more narrative input. He optains a compas from her for later use.

**[Level 1:](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#54-level-1)**
- 1.1: east and west bubble + 3 Polaroids (easy) -> NPC: hint about the connection between the compas and bubble colours
- 1.2: all bubbles + 4 Polaroids (easy - medium)
- 1.3: fusion of all learned obsticles + 2 Polaroids (medium)

After completing level I the player gets to see the first memory he collected in that game. Before spawning in the hub a gallery animation is initiated in which the polaroid picture gets glued into a photo album. After that the player gets yet again automaticly teleported into the hub, where he can choose to start level II. Now the photo album on the desk is unlocked. In the story room of level II (2.0) the player meets the adult version of the NPC. This version is more concentrated and clear than the old lady. The player gets more story and character inside.

**[Level 2:](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#55-level-2)**
- 2.1: bars + orange Enemy + 1 Polaroids (easy - medium) -> NPC: warning on the opponent's deadly tendencies
- 2.2: bubbles + orange Enemy + 5 Polaroids (medium - hard)
- 2.3: fusion of all learned obsticals + 4 Polaroids (medium - hard)

The gallery sequence of level 2 is initiated and the player returns to the hub. Entering the story room of level 3 he meets the teen version of the NPC, with which he has another conversation for narrativ input.

**[Level 3:](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#56-level-3)**
- 3.1: bubbles + bars + pink Enemy + 6 Polaroids (medium) -> NPC: Warning on the shape-shifting tendencies of the enemy
- 3.2: bubbles + bars + pink Enemy + 4 Polaroids (medium - hard)
- 3.3: everything together + 6 Polaroids (hard)

After completing the last level the game is won. A outro sequence is initiated to sum things up and complete the story. The start screen appears again (and the player is left alone with the music and athmosphere to cry their eyes out).

**Obstical Design:**

The levels are structured in such a way that the player is first taught the basic mechanics. With each room, a new challenge/mechanic is added. Except for level 3, in which the levels just get harder until the end.

In the **tutorial**, the player learns how to move **bars** and use **bubbles**. To test the matter, both mechanics are brought together at the end of the level.

In **level 1**, the mechanics of the bubbles are deepened and all **4 different types** are added. In addition, the actual core mechanics of the **collectibles** are added. At the end of this level, the player should have understood the basic mechanics of the bubbles and bars.

Because in **level 2**, the **orange enemy** is introduced. He has to be killed by using the bubble mechanics to get the necessary polaroids and blocked with bars so that he does not kill the player.

In **level 3**, the orange enemy is replaced by the **pink enem**y. These new mechanics that also require interaction with Polaroids. Due to the transformation ability of the enemy, the player can still use what he has learned in level 3. Level 3 thus contains **all the mechnaics learned** in the previous levels.

Overall, the levels build on each other in their introduction to the mechanics and in their challenges.

### 5.2.2 Dramatugy

The diagram is divided into three graphs, with the "tension" graph resulting from the other two.

Firstly, the learning process is shown as a **blue graph**. This illustrates the learning performance on new mechanics and the difficulty of these. For example, learning a new mechanism is more difficult than combining two known ones.

In addition, the general difficulty of the puzzles in the levels is shown with a **yellow graph**. However, these are only approximate values, as each player perceives the difficulty differently.

The **green graph** is the average of the other two graphs and represents the course of challenge for the player. It describes a slightly fluctuating but steadily rising curve, which indicates a pleasant game experience; not too boring, but not too exciting either.

Independently of the green graph, the **red graph** shows the presence of the enemies and how difficult they are to defeat. It is noticeable that it increases the difficulty of the levels (yellow graph) despite decreasing learning effort (blue graph). Thus, in the later course of the game, it is no longer the learning of new mechanics that is decisive for the difficulty of the levels, but the number and type of enemies.

![WhatsApp Image 2023-09-08 at 01 38 21](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/3935e577-339b-4a44-93bb-ed172e212792)

- **BS:** back story of the game; the life of the woman and the cat with is shown in the collected gallery pictures
- **AP:** the woman is laying on her death bed and the cat decides to help her die a peacefull death -> she enters the womans mind
- **PP1:** the cat has passed the tutorial for the basic mechanics and is given the compas to navigate by herself and find the lost memories -> Will she be able to find all the memories?
- **MP:** the cat has found the first gallery picture and is hopefull to find the rest aswell; she now enters a area with enemies
- **HP:** the pink enemy apears; this is the hardest obsticle, the final challenge to test her abilities
- **PP2:** the cat passed level 3 and mastered the hardest puzzels with the pink enemies and collected all memories -> the game is won
- **E:** The cat managed to find all memories and reminds her friend of the beautyful life she had; the woman dies peacfully with her lifelong companion accompaning her

**I (Initiation): Level 0 - 1**; the cat learns everything about the enviornment of the womans mind and gets to know the different stages of her mind -> at the end of level 1 all environmental mechanics are mastered

**II (Konfrontation): Level 2 - 3**; the first type of enemy appears and the cat has to combine her knowlege to overcome this obsticle and collect the memories by killing the new enemy

**III (Resolution): Outro**; the cat passes level 3 and finds all memories -> she accomplished her mission and gets to help her friend

## 5.3 Level 0 (Tutorial)

### 5.3.1 Greyboxing and layout

The sketch shows the finished level in its raw form. Based on this, the greyboxing was created in Tiled. Only the colour palette was used as placeholder tiles. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the greyboxing can be found in the annex.

Overall, the sketch is much clearer and was therefore used as a template for creating the actual level file. Another reason to use the sketch as a template and not the greyboxing is the error rate when copying another intermediate step. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the sketches can be found in the annex.

**Level 1.0:**

This is just the instroduction room for **story input** and vague hints for puzzle solving.

![raum1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/d3348163-bf42-4ea7-a444-a42d602d53c1)



**Level 0.1:**

Level 0.1 is relatively clear and contains only one mechanism: **the bars**.

![level 0 1 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/b3fb3d83-afd5-4742-b6ec-e15df5799146)

![level_0_1_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/ab994e52-29e0-4a87-9bf3-4bc8296383ba)

![level_0_1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/3b60d547-12d3-4612-9335-9e86a8d1da91)



**Level 0.2:**

Level 0.2 has a little more filled space, but still only one new mechanic: the **east bubbles**.

![level 0 2 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/d8d87c60-bf23-4e27-aa96-d55376e13b53)

![level_0_2_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/9a0812d6-768a-4b83-9782-98dcc9a06aa9)

![level_0_2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/5ccefde2-8472-45a1-ae2b-fcc8b25cc153)



**Level 0.3:**

Level 0.3 contains the combination of both mechanics: **bars and bubbles**.

![level 0 3 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/59f64eaa-56d8-41af-8b61-341befa85b64)

![level_0_3_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/8fda2099-540b-4aaf-a5bd-0f2458c4ed3a)

![level_0_3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/17e50fa1-51c4-4217-85ff-ed2e2ad8dd91)



### 5.3.2 Beatchart

A beatchart is a good tool to get a quick overview of the most important things of a level. More detailed information about some of the topics can be found under the respective headings.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .7in .79in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{background:#D9D9D9;
	mso-pattern:black none;}
.xl66
	{vertical-align:top;
	white-space:normal;}
.xl67
	{text-align:left;
	vertical-align:top;
	white-space:normal;}
.xl68
	{vertical-align:top;
	background:#D9D9D9;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Element | 0.0 | 0.1 | 0.2 | 0.3
-- | -- | -- | -- | --
Location | hospital like bedroom in farmhouse (Part of the   personality center of her mind) | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   part of memory center of woman's mind
Gameplay | NPC interaction, walking | walking, moving bars | walking/ digging close,   distance), doging bubbles (east) | walking/ digging, moving bars,   doging bubbles (east)
[Objective](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#533-placement-in-dramatugy) | story and character input | bar itroduction | east bubble introduction | merge of blocks and east bubbles
[Story beat](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#535-story) | Cat meets grandma in her mind and   talks to her. Due to her old age she is clearly confused and choatic. She   can't explain certain things, but is still very happy to see her old friend. | Cat enters the old woman's   confusing mind and finds herself in a maze of unimportant, slowing down   memory clutter. | Cat voyages deeper into a more   befuddled area of the mind and finds the first bits of memory floating   around. However, these are inconsequential, distracting scraps that confuse   her on contact and end the mission. | The deeper she gets the more   chaotic the mind becomes. There are no memories to collect in this area, but   she has learned important things for her journey through the mind. She tries   to go.
Item | - | - | - | -
[Enemies](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#44-enemies) | - | - | - | -
[Mechanics](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#4-game-elements-and-mechanics) | NPC dialouge | moveble bars (block each other,   have to be pushed in right directions -> horisontal, vertical (like rush   hour)) | removeble clouds, bubbles which   fall eastwise and kill when falling | moveble blocks, removeble clouds,   falling east bubbles
[NPC](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) | old lady | - | - | -
Amount of [Collectibles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#461-collectibles-ingame) | - | - | - | -
[Memory](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#462-gallery-pictures) | talks a little bit about   relationship to cat and mental state | - | - | -
Stage of Life | old age | old age | old age | old age
[Style](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#537-layout-design) | sterile, hospital like, empty,   calm | little bit maze like, yet   structured | more chaotic, but still not   overwelming | a little chaotic and confusing
Colour mapping | cold sterile colors (life is   coming to an end) | bright colours in translucent   infront of dark voidlike background | Solid, monotonous, lighter   colours for the surrounding elements and bright splashes of colour to mark   the bubbles. | Chaotic mixture of everything,   distributed, not area-wide



</body>

</html>

### 5.3.3 Placement in dramatugy

![dramatugy level 0](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/8a0272b2-2393-4321-902c-baff1c4631cd)

This image is an excerpt from the [Dramatuy](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#522-dramatugy) section. It shows the graphs of learning effort (blue), tension (green) and difficulty (yellow).

Level 0, the tutorial, is designed to teach the player the basic mechanics of the bars and bubbles. The individual rooms are not really difficult yet and only one mechanic is taught at a time. At the end of the level, the player's skills are tested by connecting the two mechanics with each other, thus creating a different mode of operation. A transfer performance is required. 

Thus, the level of difficulty per room increases, whereas the learning performance decreases after learning the bubble mechanics. Overall, the mechanics of the bubbles are more difficult to learn than those of the bars, which is why the blue graph is highest in level 0.2.

### 5.3.4 Level Progression

In this chapter, the ideal solution path for the rooms is discussed. The rooms can also be solved in a more complicated way, but these instructions guarantee a smooth passage. A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the annex.

**Level 0.1:**

![level 0 1 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/efa6f5c2-b98a-4dbf-aa04-ac3013699974)

**Level 0.2:**

![level 0 2 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/752c013a-4774-48dd-b0f6-9b3cd6156e83)

**Level 0.3:**

![level 0 3 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f6ea327c-c07f-449c-b979-9a82cdd2b6f8)

### 5.3.5 Story and narrative

Level 0 is all about **introductions and finding your way around**. In this level, the only story input is via the NPC in the story room and its directions ingame. 

In the story room, the player **gets to know the old woman**, the **relationship** between her and the player character and the player's mission a little. The old woman is very happy to see her friend, but she doesn't really know how to help the player, because she herself, due to her old age, can no longer find her way around in her mind. Despite her seemingly incoherent statements, she actually gives the player hints about upcoming mechanics.

In level 0.1, she speaks to the player out of her mind. She is not physically present. However, since this is her spirit, she is practically omnipresent and can communicate with the player at any time. In this case, she talks about seemingly trivial things, like memory clutter, which blocks the way and which she always pushes back and forth, but which does not go away. In this way, she indirectly **hints at the functioning of the bars** and their narrative basis.

Level 0.1 forms a special feature, because in it the final challenge with the **pink enemies is foreshadowed**. A single pink enemy hovers in a demarcated area of the playing field without the player being able to interact with it.

### 5.3.6 Layout Design

In the level design, attention was paid to various design elements. In particular, however, the **golden section, the spiral and the golden rectangle** were taken into account in connection with the perception of filled and empty areas. The design rules are marked by **blue guide lines** in the level sketches.

The path of almost all levels roughly follows the course of the spiral. The entrance is usually at the beginning of the spiral and the exit near the end. Especially in all 3rd rooms, the exit is exactly in the centre of the spiral. In addition, the rooms are usually divided into sections by the lines of the golden section.

![level 0 1 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/522394ee-4204-4684-922c-65767888d582)

The space is divided into two halves: The left introduction area and the right continuation. The puzzle on the left side is relatively simple and quick to solve. It helps to understand the bars. The right side is not as obvious, but still easy to solve. 

The path along the spiral is visible through the direction of the bars, the boundary of the walls and the empty space in the middle. The exit and thus the more difficult puzzle of the room is highlighted by the higher number of bars in this area.

![level 0 2 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/8c3367c2-abf7-4b06-ab55-e092fda2c580)

This room is far more confusing, but here too there are 3 divided areas.

On the left, the mechanics of the bubbles are introduced through trial and error. This is then deepened in the middle and tested on the right side.

The bubbles are the most colourful thing in the level and thus ideal as signposts, as they stand out from the background. The path and intensity of the puzzle is illustrated by the position and number of bubbles.

![level 0 3 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/3a9e7fa0-d86f-47ec-a91b-9e6e58872735)

Here again, there are three areas, which can be divided into introduction, continuation and examination from right to left. and are separated from each other by the golden section.

The path is also illustrated here with the bubbles, although it deviates from the ideal line in the middle section.

## 5.4 Level 1

### 5.4.1 Greyboxing and layout

The sketch shows the finished level in its raw form. Based on this, the greyboxing was created in Tiled. Only the colour palette was used as placeholder tiles. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the greyboxing can be found in the annex. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the sketches can be found in the annex.

**Level 1.0:**

Level 1.0 is again the story room. Here the player is given the **compass**.

![raum1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/d219c4b1-4448-4468-bd35-c2d82fdee09a)

**Level 1.1:**

Level 1.1 contains **east and north bubbles**, as well as **polaroids**.

![level 1 1 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/97da5718-3f6f-4d73-8414-2d142bfa0109)

![level_1_1_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/36f4f741-5023-4558-9865-b1d25692de9e)

![level_1_1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/14198484-ac80-4e56-a2c9-7abcee234467)

**Level 1.2:**

Level 1.2 contains all types of **bubbles and polaroids**.

![level 1 2 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/4823344b-4fd2-4d19-8df3-b848d2bac4d2)

![level_1_2_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/aa742b03-2e2b-4d4a-b2e2-df18580e90e8)

![level_1_2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e12c7082-f7e7-46c8-885b-2cc0c6870ab8)

**Level 1.3:**

Level 1.3 is a combination of all the mechanics learned: **bars, all bubbles and polaroids**.

![level 1 3 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/021d5694-be03-458d-bc0d-b9e0d5836bc3)

![level_1_3_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/08418220-a410-4e06-a9b1-32ec815731bb)

![level_1_3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/63005a02-fe7b-43b1-8850-23f9a46ad0c0)


### 5.4.2 Beatchart

A beatchart is a good tool to get a quick overview of the most important things of a level. More detailed information about some of the topics can be found under the respective headings.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .7in .79in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{vertical-align:top;
	white-space:normal;}
.xl66
	{text-align:left;
	vertical-align:top;
	white-space:normal;}
.xl67
	{background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{vertical-align:top;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{mso-number-format:"dd\/\\ mmm";
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Element | 1.0 | 1.1. | 1.2. | 1.3.
-- | -- | -- | -- | --
Location | hospital like bedroom in   farmhouse (Part of the personality center of her mind) | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   deep part of memory center of woman's mind
Gameplay | NPC interaction, walking | walking/ digging, doging/ using   bubbles (north, east), collecting polaroids | walking/ digging, doging/ using   east, south, west, north bubbles, collecting polaroids | walking/ digging, moving bars,   doging/ using bubbles
[Objective](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#543-placement-in-dramatugy) | story and character input; item   handover | north bubble and collectible   (polaroid) introduction | south and west bubble   introduction (combination of all bubble typs); introduction of polaroids, one   block away | merge of bars, all bubbles and   polaroids
[Story beat](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#545-story) | Old woman apologises for sending   the player to the wrong room. Tells them that she is having trouble finding   her way around and tells them about a trick to make it easier. She forgets   again at first, but then gives the compass for the directions of the bubbles. | The old woman was right. There   are more different, confusing memory bubbles in this area. But with the   compass and a bit of thinking, you can find your way around. There are also   important memories to collect here at last. | It is becoming more and more   difficult. Confusing thought bubbles fly in all directions and if you're not   careful, the mission is over sooner than you think. At the same time, the   yield of important memories is also higher here. (yellow Enemies are teased   here, but not interactible) | Deep inside the mind, the ratio   of important memories to dead weight and trivial memories decreases. It only   becomes more difficult and dangerous for the kitten. The haul of memory   pieces should be enough. It is time to go.
Item | [compas](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#451-bubbles) | - | - | -
[Enemies](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#44-enemies) | - | - | - | -
[Mechanics](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#4-game-elements-and-mechanics) | NPC dialouge | removeble clouds, north- and   eastwise falling bubbles, collectible polaroids | removeble clouds, bubbles for   all directions, collectible polaroids | moveble bars, removeble clouds,   falling bubbles, collectible polaroids
[NPC](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) | old lady | - | - | -
Amount of   [Collectibles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#461-collectibles-ingame) | - | 3 | 4 | 2
[Memory](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#462-gallery-pictures) | input about mental state and   navigation through mind | - | - | The first great memory is one of   the newest. It shows the woman and the cat enjoying a sunset on the veranda   of their shared house. For the woman, this passage means a happy retirement.
Stage of   Life | old age | old age | old age | old age
[Style](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#547-layout-design) | sterile, hospital like, empty,   calm | some free space for better   overview, a lot bubbles but still not overwhelming | less bubbles but more different   typs -> more chaotic, but still not overwelming | a little stuffed, overwhelming   and confusing
Colour   mapping | cold sterile colors (life is   coming to an end) | warm, bright colours infront of   dark voidlike background -> cold tones for enviornment, warm for   interactibles | more variety of bright colours,   distinction between cold enviornment colours and bright interactible colours | Chaotic mixture of everything,   still some distinction between enviornment and interacibles



</body>

</html>


### 5.4.3 Placement in dramatugy

![dramatuy level 1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e189b2ef-6b02-4053-98e9-0dbc200fe468)

This image is an excerpt from the [Dramatuy](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#522-dramatugy) section. It shows the graphs of learning effort (blue), tension (green) and difficulty (yellow) of level 1.

Level 1 is for the **deepening of the basic mechanics**. As a problem-free understanding of these is a prerequisite for mastering the next level, this level serves as preparation for the next level. Nevertheless, the level relies on a slow increase in the difficulty of the bubbles, as this mechanic can quickly seem overwhelming. Assistance is provided by the **compass**. In addition, the actual core mechanics of the game are introduced for the first time in this level: The ** Polaroids**. 

The graphs illustrate nicely that the learning effort (blue graph) does not increase drastically, as all the mechanics are already known in principle. The difficulty therefore lies mainly in the puzzles and only to a small extent in learning the new bubble types. This explains the diverging graphs towards the end of the level.

### 5.4.4 Level Progression

In this chapter, the ideal solution path for the rooms is discussed. The rooms can also be solved in a more complicated way, but these instructions guarantee a smooth passage. A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the annex.

**Level 1.1:**

![level 1 1 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/da58d196-661b-477b-ac8f-fa21c1edb2cd)

**Level 1.2:**

![level 1 2 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/bcfab0e4-b7c6-4a20-8c91-ee2620d5cd43)

**Level 1.3:**

![level 1 3 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/bfe4032e-d1aa-4083-90e4-3d623df0293d)

### 5.4.5 Story and narrative

Level 1 is all about getting a **deeper understanding**. The player gets story input via the NPC in the story room.

In the story room, the old woman apologises for the choas in her head and for sending the player to the wrong room without memories. Now she actively tries to help and after a short time hands over the compass as a **navigation tool**. 

In this level, the NPC no longer speaks in-game. The player is on his own to master the new challenges.

In level 1.2 there is again a special feature with relatively quick effects. Once again, an enemy can be seen in a separate area. This time, however, it is an orange enemy. This is a **reference to level 2**, in which the first enemies appear.

### 5.4.6 Layout Design

In the level design, attention was paid to various design elements. In particular, however, the **golden section, the spiral and the golden rectangle** were taken into account in connection with the perception of filled and empty areas. The design rules are marked by **blue guide lines** in the level sketches.

The path of almost all levels roughly follows the course of the spiral. The entrance is usually at the beginning of the spiral and the exit near the end. Especially in all 3rd rooms, the exit is exactly in the centre of the spiral. In addition, the rooms are usually divided into sections by the lines of the golden section.

![level 1 1 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/ea0deacf-f6f5-4056-8c01-0765f10d0876)

Level 1.1 is more or less chaotic. There is an accumulation of bubbles towards the end of the spiral and fewer bubbles at the beginning, but it is not as clear as in other levels. This is mainly due to the fact that the solution path in the middle part deviates from the spiral.

![level 1 2 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/2ffec454-9dd5-479d-85ac-f7986c3804b8)

In level 1.2, all the collectibles are in the spiral and the bubbles are also arranged along the spiral. The solution in this level does not deviate too much from the course of the spiral. 

This level is also divided into 3 parts from right to left. There is a Polaroid in each section and they are separated from each other by the golden section. They are all divided into introduction, transition and trap.

![level 1 3 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/47f72cdf-61f4-482f-8b44-e1b9da4aad92)

The line of sight in level 1.3 is mainly directed by filled and empty rooms. So the most clouds and bubbles are along the course of the spiral. The Polaroids are also located along this. Although the solution path deviates from the spiral in detail, it describes it very precisely. The end is in the centre of the spiral.

## 5.5 Level 2

### 5.5.1 Greyboxing and layout

The sketch shows the finished level in its raw form. Based on this, the greyboxing was created in Tiled. Only the colour palette was used as placeholder tiles. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the greyboxing can be found in the annex. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the sketches can be found in the annex.

**Level 2.0:**

Level 2.0 is the story room. Here the player gets to meet the [adult version](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#242-woman) of the woman.

![raum2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/848f65c3-4a7e-4769-8d0a-fd236696a49c)

**Level 2.1:**

Level 2.1 contains **bars, a orange enemy**, as well as **polaroids**.

![level 2 1 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/9229b918-bd26-4b96-a23d-56307c9492dd)

![level_2_1_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e37b9365-5194-4326-b2f6-2c04e40788e5)

![level_2_1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/945c4f7b-d0f1-4604-9a14-12caa1db18a0)

**Level 2.2:**

Level 2.2 contains all types of **bubbles, orange enemies and polaroids**.

![level 2 2 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/d72f1879-6812-49c5-8bae-cd331de16a5e)

![level_2_2_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/c1ee84e8-e2be-4d90-bca8-47a9222f557f)

![level_2_2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/1ecb3198-4c03-481c-b02f-b9b5c67a0494)

**Level 2.3:**

Level 2.3 is a combination of all the mechanics learned: **bars, all bubbles, orange enemies and polaroids**.


![level 2 3 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e6664c88-737c-4246-884c-58a3e80d9790)

![level_2_3_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/2df53da2-a09b-4ff9-a723-7e605f0287d3)

![level_2_3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/b6342db0-d9a4-460f-b2ff-70f4db784391)


### 5.5.2 Beatchart

A beatchart is a good tool to get a quick overview of the most important things of a level. More detailed information about some of the topics can be found under the respective headings.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .7in .79in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{vertical-align:top;
	white-space:normal;}
.xl66
	{text-align:left;
	vertical-align:top;
	white-space:normal;}
.xl67
	{background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{vertical-align:top;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{mso-number-format:"dd\/\\ mmm";
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Element | 2.0 | 2.1. | 2.2. | 2.3.
-- | -- | -- | -- | --
Location | adult bedroom in farmhouse (Part   of the personality center of her mind) | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   deep part of memory center of woman's mind
Gameplay | NPC interaction, walking | walking/ digging, moving bars,   dodging orange enemy, collecting polaroids | walking/ digging, doging/ using   bubbles, collecting polaroids, dodging/ killing orange enemy | walking/ digging, moving bars,   doging/ using bubbles, collecting polaroids, dodging/ killing orange enemy
[Objective](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#553-placement-in-dramatugy) | story and character input | orange enemy introduction | bubble, enemy combination;   orange enemies can/ must be killed in order to gain memories | merge of bars, all bubbles,   polaroids and orange enemies
[Story   beat](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#555-story) | Tidier and more structured phase   of life. You notice that the woman is a bit stressed by work and life and   tries to manage everything in the best possible way. She talks about the   fears and dangers of life, which are very present in her phase of life. Nevertheless,   she has learned to deal with negative experiences and to see the positive in   life. This makes everything a lot easier. | The beginning of the memory   centre is still clear, but a new challenge appears. Negative memories have   crept into this part. The player should steer clear of these, because they   simply buzz around in the mind and should really not be collected by the cat.   After all, she doesn't want to remind her friend of the sad things in life   ... | Fears and sad experiences are   part of life. The trick is not to despair about them and to learn to deal   with them. You can do this, for example, by distracting yourself and looking   at things from a different perspective. Sometimes you can also see the good   things in them, what you have learned from them, or at least that you have   mastered them. | In this very deep area of   memories, everything comes at once and it is a challenge to manage the bad   memories with so much clutter and unimportant things. In addition, the number   of Polaroids shrinks again. There is not much more the cat can do for her friend   here. It is time to go.
Item | - | - | - | -
[Enemies](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#44-enemies) | - | 1x orange | 2x orange | 1x orange
[Mechanics](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#4-game-elements-and-mechanics) | NPC dialouge | removeble clouds,  collectible polaroids, walking orange   enemies who can kill on contact, movble bars | removeble clouds, falling   bubbles, walking/killing orange enemies, collectible polaroids | moveble bars, removeble clouds,   falling bubbles, walking/ killing orange enemies, collectible polaroids
[NPC](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) | adult woman | - | - | -
Amount of   [Collectibles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#461-collectibles-ingame) | - | 1 | 1 + 4 from enemies= 5 | 2 + 2 from enemy= 4
[Memory](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#462-gallery-pictures) | input about mental state and   obsticals in live | - | - | The purchase of the country   house is shown. This memory represents the feeling of success and fulfilled   dreams in this phase of life.
Stage of   Life | middle age | middle age | middle age | middle age
[Style](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#557-layout-design) | tidy, practicable, but still   soothing | only bars and a lot of free   space -> structured and not overwhelming (good for better familiarsation   with enemy) | more complicated, a little   confusing -> you need to sort your mind in order to overcome bad memories | a lot is going on. Ist hard to   keep the overview, chaotic
Colour   mapping | warm, soothing colors (life is   at its peek, stress needs comfort) | bright colours in translucent   bars infront of dark voidlike background, vibrant orange for enemy (and   bright colour for polaroid) | distinction between enviornment   and interactibles, enemies pop out because of their vibrant, solid colour | Chaotic mixture of everything,   still some distinction between enviornment and interacibles



</body>

</html>


### 5.5.3 Placement in dramatugy

![dramatugy level 2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/8266ebc5-5932-4f97-b153-4c87eb422252)

This image is an excerpt from the [Dramatuy](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#522-dramatugy) section. It shows the graphs of learning effort (blue), tension (green) and difficulty (yellow) of level 2.

Level 2 is for the **introduction of the opponents**. The player has already passed the point of no return and must now face more difficult challenges than the basic mechanics. This level requires a talent for combination, because the orange enemies are introduced. Only one mechanic is added, but this requires that all previously learned mechanics have been mastered.

Therefore, the learning curve (blue) is relatively low at the beginning of the level. The enemy can kill you and you have to be careful not to let him go, but this room is mainly based on understanding the basic mechanics.

In room 2.2 the learning curve is the highest, because there you have to kill the enemy, which requires not only the understanding of the other mechanics, but also their implementation. However, the difficulty (yellow) of this level is not as high as the learning effort, because the complexity of the puzzles in relation to the enemies (red) is low.

At the end of the level, all the learned mechanics appear again. There is no need to learn new ones, but the amount of mechanics increases the difficulty of the puzzles (yellow) and the killing of the enemies (red).

### 5.5.4 Level Progression

In this chapter, the ideal solution path for the rooms is discussed. The rooms can also be solved in a more complicated way, but these instructions guarantee a smooth passage. A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the annex.

**Level 2.1:**

![level 2 1 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f61da350-ddc6-4c7c-b811-2d7ad9d3ac9b)

**Level 2.2:**

![level 2 2 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/11a55de3-b2b9-4dcf-bd90-275fc2e16c31)

**Level 2.3:**

![level 2 3 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/5b25a137-4a5c-43ec-b4dc-2c03ed6a5efc)

### 5.5.5 Story and narrative

Level 2 is all about **challenge**. The player gets story input via the NPC in the story room and its directions ingame.

In the story room, the player gets to know the adult version of the woman. This version is much clearer than the old woman. Nevertheless, the cat notices how stressed her friend actually is. In this room, the player learns more about the life phase of being an **adult with all its ups and downs**. In doing so, the NPC references good and bad memories in life. The NPC stops talking approptly.

In-game, the NPC picks up exactly where he left off. It seems to the player that the woman was too stressed and therefore forgot to finish her story. The NPC explains how he has learned to **deal with bad experiences** and thus gives a direct hint on how to deal with orange enemies.

### 5.5.6 Layout design

In the level design, attention was paid to various design elements. In particular, however, **the golden section, the spiral and the golden rectangle** were taken into account in connection with the perception of filled and empty areas. The design rules are marked by **blue guide lines** in the level sketches.

The path of almost all levels roughly follows the course of the spiral. The entrance is usually at the beginning of the spiral and the exit near the end. Especially in all 3rd rooms, the exit is exactly in the centre of the spiral. In addition, the rooms are usually divided into sections by the lines of the golden section.

![level 2 1 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/2941660a-9495-4a18-9ab2-c0b877827c94)

Level 2.1 is visually clear to divide in half, as there is a large empty space in the middle. The first part serves as a recapitulation of how the bars work without bubbles and the second part is the actual puzzle with the enemy. 

In this level, the solution is only roughly oriented on the spiral.

![level 2 2 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/b003c8d5-a45c-4f2b-ac85-50e7a7e1a4a9)

Level 2.2 is again divided in a very exemplary way. Three sections from left to right can be seen: Introduction of the killing mechanics, Preparation and Challenge.

The detailed path is roughly oriented to the spiral and generally very close to it. The bubbles as well as the single polaroid are arranged along the spiral to guide the line of sight. In addition, the area that is not touched by the spiral is rather uninteresting for the player, as it serves the movement of the enemy.

![level 2 3 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/bfb04ea1-b8b8-4463-b13c-f92e22c87fb4)

In level 2.3, it is rather the clouds that are eye-guiding. All other elements are only roughly arranged along the spiral. The path to the solution does not follow the spiral either.

Nevertheless, the level can be divided into two parts from right to left: The creation of a passage and the killing of the enemy. Part 1, however, takes up a lot of space.

## 5.6 Level 3

### 5.6.1 Greyboxing and layout

The sketch shows the finished level in its raw form. Based on this, the greyboxing was created in Tiled. Only the colour palette was used as placeholder tiles. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the greyboxing can be found in the annex. A [legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) for the sketches can be found in the annex.

**Level 3.0:**

Level 3.0 is the story room. Here the player gets to meet the [teenage version](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) of the womans mind.

![raum 3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/7be1715e-3d66-4ea9-a616-76766405ff31)

**Level 3.1:**

Level 3.1 contains **bars, alle bubbles, pink enemies**, as well as **polaroids**.

![level 3 1 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/33a65ce5-b36d-4fdf-8ecd-aa12263975c2)

![level_3_1_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/9545d6ed-39a8-4d38-bd78-6b5c1584b116)

![level_3_1](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/a4b7b4cc-618d-47e2-96bb-efa06b92da43)

**Level 3.2:**

Level 3.2 contains all types of **bubbles, bars, pink enemies and polaroids**.

![WhatsApp Image 2023-09-08 at 23 25 59](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f19bbc3a-3163-47e1-a316-5369396e1490)

![level_3_2_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e7980e5e-08a2-4944-9b91-d76f4d217c32)

![level_3_2](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/99efa314-75a6-433d-9905-33758eb77d49)

**Level 3.3:**

Level 3.3 is a combination of **all the mechanics** learned: bars, all bubbles, pink enemies (orange enemies) and polaroids.

![level 3 3 new](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e7bb53e7-b6ca-4dd7-9cc8-99a990931e3f)

![level_3_3_gb](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f7be1492-ba47-4b3b-a071-cd568ae68a1a)

![level_3_3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/127de6d8-d033-47b4-aab0-2a952e622ce9)




### 5.6.2 Beatchart

A beatchart is a good tool to get a quick overview of the most important things of a level. More detailed information about some of the topics can be found under the respective headings.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/tabea/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .7in .79in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{vertical-align:top;
	white-space:normal;}
.xl64
	{text-align:left;
	vertical-align:top;
	white-space:normal;}
.xl65
	{background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{vertical-align:top;
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{mso-number-format:"dd\/\\ mmm";
	background:#D9D9D9;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Element | 3.0 | 3.1. | 3.2. | 3.3.
-- | -- | -- | -- | --
Location | Children's room (Part of the   personality center of her mind) | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   part of memory center of woman's mind | night sky like, cloud castle,   deep part of memory center of woman's mind
Gameplay | NPC interaction, walking | walking/ digging, moving bars,   dodging/ killing orange enemy, dodging pink enemies, collecting polaroids | walking/ digging, moving bars,   dodging/ killing orange enemy, dodging pink enemies, collecting polaroids | walking/ digging, moving bars,   dodging/ killing orange enemy, dodging pink enemies, collecting polaroids
[Objective](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#563-placement-in-dramatugy) | story and character input | pink enemy introduction   (importality, transformation to orange mortal enemy when consuming polaroids) | everything is included, now it   just gets harder | everything is included, now it   just gets harder
[Story   beat](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#565-story) | In childhood, everything is so   much more colourful and crazy than in the rest of life. So the teenage woman   is much more energetic, but also much more sensitive. The smallest things can   be the most beautiful, but the more drastic are bad experiences. These wounds   may never heal properly again ... | Traumatic memories cannot be   overcome simply by distraction. It takes a little more than that. However, if   you deal with them and perhaps find a few good memories in them, even if it   is only the people who supported you, they may seem more bearable over time.   It is not easy, but the success of overcoming them is a beautiful memory that   is worth working for. | the old woman is on the edge of   dying and everything comes together. It get’s harder and harder to navigate   through her mind as she slowly begins to die. | Her life is comming to an end.   Her mind is falling a part. A lot of structure just disapears and only the   different memories remain. But they are vanising aswell. The cat doesn´t have   a lot time to collect the last memories. She hast to return back to reality   after collecting this last precious memory.
Item | - | - | - | -
[Enemies](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#44-enemies) | - | 2x pink | 1x pink | 2x pink
[Mechanics](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#4-game-elements-and-mechanics) | NPC dialouge | removeble clouds,  collectible polaroids, walking pink enemies   who can kill on contact, cannot be killed and transform into mortal orange   enemies in contact with polartoids, movble bars, falling bubbles | removeble clouds, falling   bubbles, walking/killing orange enemies, collectible polaroids | moveble bars, removeble clouds,   falling bubbles, walking/ killing orange enemies, collectible polaroids
[NPC](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#43-npcs) | teenage woman | - | - | -
Amount of   [Collectibles](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#461-collectibles-ingame) | - | 2 + 4 from enemies= 6 | 2 + 2 from enemies= 4 | 2 + 4 from enemy= 6
[Memory](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#462-gallery-pictures) | input about mental state and   obsticals in live | - | - | The first time the cat and the   woman met in the middle of the forrest is the last memory the old woman sees   before she dies.
Stage of   Life | young age | young age | young age | young age
[Style](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#567-layout-design) | colourfull, untidy, childlike | relating to the life phase,   colourfull and chaotic, hard to keep the overview | more complicated, a little   confusing | clearer, no structure anymore
Colour   mapping | wild mixture of bright colours   (life is colourfull and crazy with the fantasy of a child) | bright colours infront of dark   voidlike background, vibrant pink (orange) for enemy (and bright colour for   polaroid) | bright colours infront of dark   voidlike background, vibrant pink (orange) for enemy (and bright colour for   polaroid) | bright colours infront of dark   voidlike background, vibrant pink (orange) for enemy (and bright colour for   polaroid)



</body>

</html>


### 5.6.3 Placement in dramatugy

![dramatugy level 3](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e0dc1849-8ae9-4095-9750-e8c705b70602)

This image is an excerpt from the [Dramatuy](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#522-dramatugy) section. It shows the graphs of learning effort (blue), tension (green) and difficulty (yellow) of level 3.

Level 3 is about the **greatest challenge**. The player is at the climax of the action. The pink enemies are introduced. In this level there is no longer a step-by-step approach to the mechnaics, but only an increase in level difficulty.

The graphs illustrate this well. The learning curve (blue) decreases steadily after it peaks in room 3.1. There are no more new mechanics to learn. Nevertheless, the puzzle difficulty (yellow) remains relatively high. This is influenced by the Enemy Graph (red). The killing of the enemies becomes increasingly difficult and so the difficulty of the puzzles also increases.

### 5.6.4 Level Progression

In this chapter, the ideal solution path for the rooms is discussed. The rooms can also be solved in a more complicated way, but these instructions guarantee a smooth passage. A [Legend](https://github.com/infomediadesign/Paws_of_Memories/wiki/GDD#legend) can be found in the annex.

**Level 3.1:**

![level 3 1 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/230f93b0-040e-4fb4-92f4-13c2fa3cbc21)

**Level 3.2:**

![level 3 2 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f10e21ce-a510-497c-9aa2-d3469db9f684)

**Level 3.3:**

![level 3 3 w](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/6caf45ca-a564-41d0-81c1-debcc414c796)

### 5.6.5 Story and narrative

Level 3 is all about the **final battle**. The player gets story input via the NPC in the story room and its directions ingame.

In the story room, the player gets to know the teeage version of the woman. This phase of life is characterised by **colourful chaos and great emotions**. And the NPC is also like that: quirky and energetic. Negative experiences in this phase of life can quickly become huge, unfascinating problems and may mark the person forever. Such **traumatic memories** are in level 3. The NPC does not address them directly, because teenagers do not like to talk about their feelings. But in their conversation, the teenager mentions the burden such memories mean and that they are not easy to cope with.

In-game, the NPC notices that the player has problems with the traumatic memories and tries to develop a plan to overcome them. In this way, the player learns together with the NPC how to **kill the pink enemies**.

### 5.6.6 Layout design

In the level design, attention was paid to various design elements. In particular, however, the **golden section, the spiral and the golden rectangle** were taken into account in connection with the perception of filled and empty areas. The design rules are marked by **blue guide lines** in the level sketches.

The path of almost all levels roughly follows the course of the spiral. The entrance is usually at the beginning of the spiral and the exit near the end. Especially in all 3rd rooms, the exit is exactly in the centre of the spiral. In addition, the rooms are usually divided into sections by the lines of the golden section.

The layout structure of level 3 is not as structured as the others because of the large number of interrelated mechanics.

![level 3 1 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f6e03f0e-91d4-4e66-9df0-1f6a2740391e)

In level 3.1, design rules are almost not observed at all. Only the clouds are arranged along the spiral to guide the blcik direction a little. In addition, the last Polaroid to be collected lies in the centre of the spiral to make the goal visible.

However, the level can be divided into 3 parts from left to right: Introduction of the pink enemies, preparation and challenge.

![level 3 2s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/0b5e06d0-c252-4605-8992-3c704b011a03)

The same applies to level 3.2, which was simply not aligned with the rules.

![level 3 3 s](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/6c64f673-a1f0-46d0-8d83-3c22b103fbcb)

Level 3.3, on the other hand, is a somewhat better example. Due to the decay of the woman's spirit, this level is relatively empty. The existing structures are in high density at the centre of the spiral, where the exit is located. In the far reaches of the spiral there are only a few objects. 

This level is also divided into 2 parts from right to left: The confrontation with one enemy and the other.

# 6. Assets and style guides

The [Technical](https://github.com/infomediadesign/Paws_of_Memories/wiki/Technical-Styleguide) and [Art Styleguides](https://github.com/infomediadesign/Paws_of_Memories/wiki/Art-Styleguide) are removed from the GDD and can be found under their own tabs.

[Assetlist.xlsx](https://github.com/infomediadesign/Paws_of_Memories/files/12561931/Assetlist.xlsx)

The asset list is used for communication between artits and designer. It is structured as follows:

**group:** the superordinate group of assets to be created (serves as an overview).

**asset:** the name of the asset

**side:** sometimes several animations or pixel arts have the same name, but have to be drawn from different sides. This is what this column is for.

**Appearance:** a rough to exact description of the appearance of the asset and its mood (often there is also further background information which helps to imagine the desired asset better). If there is no or very little information about the appearance, it is up to the artists to choose. (generally, the description serves to convey the vision rather than slavishly replicating it).

**Function:** What is this asset needed for? (left blank if function is self-explanatory)

**Processed by:** Assignment of responsibility (for colour code see legend)

**Conzeptart existing:** is there a conceptart that the artist can refer to?

**Size:** size of the asset (serves to estimate the amount of work)

**Difficulty:** demand on the artistic skills (serves to estimate the amount of work)

**Status:** is it finished, is it processed, or does it still need to be done? (serves as an overview of the time schedule)

**Proirity:** How important is the completion of this asset? (for numercode see legend)

**deadline:** by when must it be completed? (free if it is already completed)

# 7. Workflow

## 7.1 Timetable

**Milestones:**

Firstly, the project is divided into different **intermediate objectives** or deadlines. These milestones serve as a **framework for time management** during the project. In this way, it is always possible to keep track of the tasks to be completed and by when the task package must be finished. The smaller sub-goals within the milestones are roughly defined before the start of a milestone and refined in the Monday meetings. 

1. [Moveable Character](https://github.com/infomediadesign/Paws_of_Memories/milestone/2) (- 01.05)
1. [Level layout and transit](https://github.com/infomediadesign/Paws_of_Memories/milestone/4) (- 05.05)
1. [Interactive Objects](https://github.com/infomediadesign/Paws_of_Memories/milestone/3) (- 07.05)
1. [Art Bible](https://github.com/infomediadesign/Paws_of_Memories/milestone/1) (- 14.05)
1. [enemies and resources](https://github.com/infomediadesign/Paws_of_Memories/milestone/5) (- 28.05)
1. [Level Design](https://github.com/infomediadesign/Paws_of_Memories/milestone/6) (- 30.06)
1. [Tech Demo](https://github.com/infomediadesign/Paws_of_Memories/milestone/10) (- 09.07)
1. [UI, Sound Design and Cut Scenes](https://github.com/infomediadesign/Paws_of_Memories/milestone/7) (- 14.07)
1. [After Tech Demo Bug fixing](https://github.com/infomediadesign/Paws_of_Memories/milestone/11) (- 31.07)
1. [Summer Break sprint](https://github.com/infomediadesign/Paws_of_Memories/milestone/12) (- 28.08)
1. [Polishing](https://github.com/infomediadesign/Paws_of_Memories/milestone/13) (- 15.09)
1. [Finalisation and Presentation](https://github.com/infomediadesign/Paws_of_Memories/milestone/8) (- 22.09)

In addition, a [project view](https://github.com/orgs/infomediadesign/projects/25/views/2) is created in GitHub that shows the exact time slots of the individual issues. In this view (as in all other views concerning issues), you can filter by assignee to see the specific tasks.

In addition, a view for the [status](https://github.com/orgs/infomediadesign/projects/25/views/3) of the tasks and one for the [overview](https://github.com/orgs/infomediadesign/projects/25/views/1) are also created. All these views serve to clearly display the issues and the task management.

## 7.2 Tool Pipelines

The **programmers** use CLion (for programming) and GitHub for data exchange and accessibility. CLion is used because we have already used it in class and in connection with GitHub.

The **artists** use the drawing programme Clip Studio Paint to create concepts, as it offers a variety of tools and brushes, allows easy revision and is a familiar programme for Diana, speeding up the work process. Pixelling is done via Aseprite. As the graphics are made digitally, a laptop and digital drawing tablet are used.

For **sound design** we use Cubase and Studio 1, which are digital audio workstation applications used for the sounds in our game. They are optimal for creating soundtracks.

The **designers** use the programmes Tiled for level maps and greyboxing, Goodnotes for conzepts and diagrams and Excel for charts and other tables.

For **management** we use Timetree, Whatsapp, Word & GitHub. Timetree is a common shared calendar which simplifies scheduling. Whatsapp is used for communication. Word is used for protokol and writing down other necessary documents. GitHub is used for data exchange, task management and time management.

Moodle is used to provide a binary distribution, including a Windows installer and quick start guide. Furthermore, an itch.io project page with text, download option, images and game trailer, as well as art book(s) will be created.

The **press material** will probably be published on Redit and LinkedIn. LinkedIn in particular is used to showcase one's qualifications and achievements in the world of work. The post on this page serves our portfolio. Reddit is chosen to generate reach. These press materials include: at least 2 social media posts, a short report (about 2,500 characters including spaces), visuals and trailer.

## 7.3 Possible difficulties

During the working process, some challenges may arise, which can be categorised as follows:

1) Teamwork
As the development of the game is a team effort, good cooperation is important. This includes mutual understanding and respect, willingness to compromise and transparent communication. Lack of/incorrect communication and reliability can lead to misunderstandings and frustration in the team and hinder a positive working atmosphere.

2) Management and coordination
Competent management coordinates a team and ensures a sensible division of labour. In this context, misjudgement of team members can lead to a workload that is perceived as unfair, while poor time management can be a stress factor, especially in critical phases of game development.

3) Technology
Of course, technical complications can also lead to difficulties, such as the failure of important communication tools and versioning tools, and thus a possible loss of data.

4) Knowledge and skills
As some team members learn about new tools during game development, knowledge of their use is limited, especially in the early stages. This can lead to team members having unequal levels of knowledge in the same field (e.g. programming), which in turn can make communication difficult. It also makes it difficult to estimate the time required. This can also lead to the problem during the development phase that some ideas cannot be implemented or can only be implemented with difficulty because the amount of work required was underestimated and one's own abilities were overestimated.

# Annex

## Legend

**State diagram:**

![Lgend](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/0fd847db-6f1d-48ca-a417-2d456773ad03)

**Greyboxing:**

![Legende schrift](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/7a160199-81f0-4c03-a601-686949e00122)

**Sketch:**

![Skizze legende](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/f7ef8404-bf31-4b00-b336-e206adb0e9b6)

**Level Progress:**

![progress legend](https://github.com/infomediadesign/Paws_of_Memories/assets/126561183/e86bee42-5c03-482f-a357-6596db5e44aa)

