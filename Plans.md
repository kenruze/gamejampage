Use my Recycler character
3rd person exploration of some spaces
Procedurally generate the space to explore
Generate the space with 3D tiles, and the room generation system adapted from Spelunky
Use a repeating geometry setup to create tile assets, and textures
Use VR to sculpt architectural sketches of tile models
Create a velvet rope that can be used to tell players that they can't interact with interesting things they are seeing
Work on my live documents website idea and use it to create updates for this game jam
Maybe the website tool is a product of this game jam?
Consider multi-platform targets for this project; Windows, Mac, mobile, VR, iOS
Give the game an in-game manual

##### New project setup
Copy Recycler and Character controller scrips from Unity Experiment project again.
Unity 2022.3.62f3 - URP
Github repo
##### Live documents setup
Write about process format
Github pages project
Data generation and extraction functions
Page generation functions
##### Procedural environment generation
Tiles/cells plan
Asset creation plan
Asset creation setup/pipeline/testing
Tile layout/room generation system
##### In-game manual
Spreads design
Model and rigging
Interactive UI development
##### Game Development
Cinemachine and follow camera setup
Multi-platform character and camera input
Test spaces
Sound/music/atmosphere
Velvet rope assets
Tile asset production
Manual design

#### Unity
Point Grid Behaviour
- collect from children
- grid dimensions, grid cell size (1)
- 3D cell behaviour (4x4 tiles)
- point data
	- bool filled
	- renderer
	- point type
- grid data array
- serialize 3D grid data
Point Grid Inspector
- 2D XZ grid with "floors"
- toggle painting
- pop out window

Tile Helper
- fill tile function - takes 8 bools or a byte