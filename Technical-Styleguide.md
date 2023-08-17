Technical Styleguide incoming...
## Art Toolchain and Dataformats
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
- yes, this does cause issues with moveable bars. So we will need to figure out a way to scale content.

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
- Tile by Tile in Levels.
- Not Tile by Tile in Hub and Story rooms.
- In Levels Collision is done with Tiled.
- In Hub and Story Rooms collision is hardcoded.

### Game levels
- one screener.
- 1 level is split into 4 Screens (3 rooms of gameplay, 1 story room).

### Camera
- Static Camera. Our game is a one screener, so the camera does not move.


### Background
- Animated image.

### parallax scrolling*
- none 

# Tile Stuff

### Game tiles
- square

### Perspective
- A mix of top-down and front view/cross section
- Cross Section in Gameplay rooms.
- Top-down in story rooms.

### Tile size:
- 24 x 24

### Playable Character:
- 1 Tile

### Tiles will be stored
- As single png.
- There is a tileset but we don't use it in the code, but for level building.
- The code reads the Tile-ID and accesses the corresponding png file.
- [List of Tile-Ids](https://github.com/infomediadesign/Paws_of_Memories/wiki/Implementation-of-Mechanics#level:~:text=List%20of%20current%20TileIds%3A)

### Tiled Levels
- Levels created in tiled are to be stored as .tmj

### Playable character to canvas ratio*
- The players sprite is 24 x 24 px, about 0,4% of the screen.

### Pixel scale value
- Pixels are not scaled.
- Rather, the screen is scaled down.
- Scaling is done on game runtime .

# Gameplay Stuff

### Movement 
- Up, Down, Left, Right?: Yes
- Diagonal?: No. The Player doesn't move at all when two buttons are pressed.
- The player can only give one movement input at a time. If another input is given, it overwrites the last movement input.

  




