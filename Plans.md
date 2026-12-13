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

#### High Level
##### New project setup ✅
Copy Recycler and Character controller scrips from Unity Experiment project again. ✅
Unity 2022.3.62f3 - URP ✅
Github repo ✅
Make a test build  ✅
##### Live documents setup
Write about process format ✅
Github pages project ✅
Data generation and extraction functions
Page generation functions
##### Procedural environment generation
Tiles/cells plan 🟩🟩🟩◽️◽️
Asset creation plan 🟩🟩🟩◽️◽️
Asset creation setup/pipeline/testing 🟩◽️◽️◽️◽️
Tile layout/room generation system
##### In-game manual
Spreads design
Model and rigging
Interactive UI development
##### Game Development
Cinemachine and follow camera setup ✅
Multi-platform character and camera input
Test spaces
Sound/music/atmosphere
Velvet rope assets
Tile asset production
Manual design


#### Live Documents Update Process
- update live documents csv with new documents, and page number changes
- update view all pages for live documents with image urls
- update manifest file for image gallery folder
- copy .md pages
- update navigation with new pages?
Automate this process  ✅
Set up itch.io page  ✅
Add an embedded build

#### Blender
Set up the tile face socket models ✅
~~Generate face socket permutations for 3D maze tiles~~ (Unity)
Connect face socket edges to make crude tile models ✅
Scattered rocks on simple tile set ✅
Velvet rope model
Velvet rope tiles
Colliders on tiles

#### Unity
Point Grid Behaviour ✅
- ~~collect from children~~
- grid dimensions, grid cell size (1) ✅
- 3D cell behaviour (grouping 2 tiles by 2 tiles by 2 tiles)) ✅
- ~~point data~~
	- ~~bool filled~~
	- ~~renderer~~
	- ~~point type~~
- grid data array ✅
- serialize 3D grid data ✅
Point Grid Inspector
- 2D XZ grid with "floors" ✅
- toggle painting
	- property drawer attribute for flattened 3D array as 1-bit texture slices painting widget
- pop out window

Tile Helper ✅
- fill tile function ✅
	- takes 8 bools or a byte ✅
	- match fill pattern with tile and rotation ✅
	- generate tile object ✅
- fill tile face sockets ✅
	- list tile face sockets ✅
	- place tile face socket prefabs ✅

FBX export package ✅
Generate tile socket combinations (29) ✅
Collider importer
Unity Recorder package

Controls cover menu

Binary helper ✅
- bit swizzle; make value from selecting bit indices in sequence ✅
	- from a byte value, build the 4 vertical wall tile socket values ✅

Tile grid
- store list of prefabs
- diff updated tile values

Tile set
- tile overrides
	- variety
- compatible alternate (stairs)

Tile grid mask

Room layout
- storage
- selection
- placement
- fill step
- sub-rooms

Level of rooms
- path
- path layouts and selection

##### More ideas
- invert filter
- filter mask
- texture to fill conversion
- filter and mask for guard-rails
- gradual slope with shorter tiles
- fill from model in volume
- tile set from boolean in blender
- the quick brown fox (every tile connection arrangement)
- reload level, save tile prefab list

##### Wrap it up now
What's not there (only most important to sharing the game)?
- i never made the velvet rope
- there's no live generation (you just play on a test pattern that i made in the editor)
	- no selection of room layouts, no room layouts at all
	- no probabilistic fill
- only one tile set, and it's grey
- there is no sound or music, or ambience
- no walls to keep you from falling off, no response when you do fall off
- no in-game manual, no menu or explanation beyond the game title
- there's no way to dismiss the game title

Finish this and stop
 - i need some kind of live generation
	 - control-g/command-g
	 - a path through the tile cells and the rest complete noise?
- summary for itch page
	- screenshots and a gif
- add reload and generate new level controls to menu cover image
- dismiss cover image screen, hide move and look controls on timer when walking

#### S.M.A.R.T. goals are Specific Measurable Achievable, and Time-bound
##### Finish this and stop (6h)
~~Create a RandomFill behaviour.~~ (Add a randomize function to manual grid fill) Generate a bool array of values using Random.Range and a threshold.
1h ✅

Add a "Generate new level" control as ctrl-g (command-g on mac). Change the ctrl-r behaviour to reset the character position to a starting point transform. Place the character at this transform on start. Create a stub behaviour for generating the level, which just reloads the level.
0.5h ✅

Create a GridCellPathFilter behaviour Choose a starting point, and then walk in random directions by 2 (cell centre to cell centre), adding the points to a path. Choose again when the next step is on the path, or out of bounds. Stop after a set number of steps, or when no next steps are available. Use the filter behaviour to set points on the path, and the centre-connection points between them to forced open.
1h ✅

Add a setting to start at the top level, and a setting to restrict choosing up for a path direction.
Move the player starting point transform to the starting point of the path after generation.
1h ✅

Install the Unity Recorder package and record a short video of moving and looking around.
0.5h

Take 3 screenshots of the game and convert the short video to a gif. Add the images to the itch.io page.
0.5h

Update the cover menu image to include controls for resetting the player position, and generating a new level.
0.5h ✅

Add a timer for when the player last moved or rotated the camera direction. When the timer is reset, fade out the keyboard controls. When the timer reaches 10 seconds, fade the controls back in.
0.5h

Write a small description of the game and submit it to the game jam on itch.io.
0.5h
