Technical Styleguide incoming...
## Art Toolchain and Dataformats
- Tools for Concepts und Sketches can be chosen freely.
- Game Art and Animation are to be done with ASEPRITE.
- Dataformats for Assets are SPRITESHEETS.
- Dataformats for TileSets are PNG
- Datafromats for TiledLevels are TMJ

- When naming something please do not use spaces.
  Data is to be named in one of the following ways:
  DataName or Data_Name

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
- (960 x 540 px) outdated
- 480 x 270
- screen was rescaled to fix sizing issue.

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
- The player moves 24 pixels.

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
- 144 *accessible* Tiles per screen

### Playable Character:
- 1 Tile

### Tilemap format
- Tiled

### Tiles will be stored* [?]
- As tile sets (.png)
- Margin (px) : (Rand)(??)

### Layers:* [?]
- Number of layers
- Detailed description: 

###Tiled Levels
- Levels created in tiled are to be stored as .tmj

### Playable character to canvas ratio*
The players sprite is 24 x 24 px, about 0,4% of the screen.


### Pixel scale value
Pixels are not scaled.
Rather, the screen is scaled down.
Scaling is done on game runtime 

# Gameplay Stuff

### Movement 
- Up, Down, Left, Right?: Yes
- Diagonal?: No. The Player doesn't move at all when two buttons are pressed.

  




