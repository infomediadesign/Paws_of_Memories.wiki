Technical Styleguide incoming...
## Art Toolchain and Dataformats
- Tools for Concepts und Sketches can be chosen freely.
- Game Art and Animation are to be done with ASEPRITE.
- Dataformats for Assets are SPRITESHEETS.

# Screen Stuff

### Default aspect ratio:
- 16:9

### Fixed aspect ratio:*
- no

### Rendering screen size:
- windowed

### User can change between fullscreen or window mode*
- yes

### Users can resize the window*
- yes, content will change this way:???

### Default rendering output size
- 960 x 540 px 

### Fixed screen size*
- no

### Aspect ratio to screen adjustment
- letterboxing

### Rotating screens/portrait format support (e.g. smartphones)
- no

### 2D/2.5D/3D
- 2D

# Game Stuff

### Player Movement
- How many Pixels does the player move?

### Game levels
- one screener.
- 1 level is split into 4 Screens.

### Camera
- Static Camera. Our game is a one screener, so the camera does not move.


### Background*
- static image

### parallax scrolling*
- none 

# Tile Stuff

### Game tiles
- square

### Perspective
- A mix of top-down and front view/cross section

### Tile size:
- Originally 24 x 24
- Multiplied by the factor 2 = 48 x 48
- 225 Tiles per screen

### Playable Character:
- 1 Tile

### Tilemap format
- Tiled

### Tiles will be stored* [?]
- individual files
- tile sets (atlas)
- Margin (px) : (Rand)
- Inner space (px) : xx?
- Sub tiles: none 

### Layers:* [?]
- Number of layers
- Detailed description: 

### Playable character to canvas ratio*
The players sprite is 48 x 48 px, about 0,4% of the screen.


### Pixel scale value
Pixel will be scaled up 2 times.
Scaling is done...

- on game runtime 

# Gameplay Stuff

### Movement 
- Up, Down, Left, Right?: Yes
- Diagonal?: No. The Player doesn't move at all when two buttons are pressed.
- Alternative?:
   -> Instead of going diagonally to the lower right, the player moves one tile down and one tile right alternately?
  




