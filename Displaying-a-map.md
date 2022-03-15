Classic rpg-games are tile-based. In TIA WinCC this look can be achieved with graphics I/O-Field and a graphics-list.

### Graphics

The graphics-list holds all necessary tiles. Tile-Sets can be found on [itch.io](itch.io), for my zelda-like-game i used parts of [this](https://gamekrazzy.itch.io/gameboy-zelda-like-dungeon-assets) set.
Split the tile-set into its pieces, online are some image-splitter, like [this](https://pinetools.com/split-image) one here.

With the tiles prepared, create your graphics-list.

![graphics-list](https://user-images.githubusercontent.com/39116976/156983306-0348af20-bd67-4f94-a409-997603464722.PNG)

In preparation for collision-detection and interacting with the game-environment it is good to order the tiles in groups, depending on what they do.
I use tile which are 16x16px but scale them up to 32x32px.

### Map-Data (Variables)

Next step is to create variables for the shown data and link them to the praphics-io-fields. For my games i choose a grid which is 10 by 8 tiles. For the scrolling-effect in the pokemon-style game this grid is expanded to 12 by 10 to achieve the scrolling-effect

![displayed_map_vars](https://user-images.githubusercontent.com/39116976/156983593-edd8121a-1e9d-41f6-ae3b-9b846e379543.PNG)

Each variable (120) now have to get linked to the graphics-io-fields. I found no better way yet, then just doing that one by one. Feel free to copy-paste from my project and do some renaming if needed.

### Map-Data (Data Generation)

#### Static Map
If the game does not scroll the map during gameplay, the map-data can be loaded directly onto to display-variables. It is recomended though to first write to temporary variables which then get loaded onto the display-variables.
This way map-information can be manipulated depending on the gamestate and the display is not flickering during those changes.
    
    SmartTags(“Tiles_0“) = Array(0,0,0,0,0,0,0,0,0,0,0,0)
    SmartTags(“Tiles_1“) = Array(0,0,0,0,0,0,0,0,0,0,0,0)
    ‘Do this for all rows.

See the pages specifically for the zelda-like game for more details on handling collision and enemies.

#### Scrolling Map
For the scrolling version map-data is bigger as the part which is displayed (obviously). The map is created as a whole and with a x-y-pointer (two integer values) a part of this map is loaded onto the display values.

    Here should be some code

For now i have no overflow-check. In the future, if the map is on the edge the character is moving to the side. For now the character is statically placed in the middle of the screen and the edges of the map should be blocked.

To achieve the scrolling-effect the tile-map expands the view of the player by one tile in each direction. If the player moves the whole map is shifted in the opposite direction and reloaded with the new x-y-pointer. By blocking the tiles on the edge the map looks like it is scrolling.

![scrolling](https://user-images.githubusercontent.com/39116976/158335464-473c99e9-6ebf-4119-9a11-13653752cc68.gif)



