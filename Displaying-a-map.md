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

tbc

#### Scrolling Map

tbc


