In here all player-animations (moving around, attacking and so on) are handled.

All kind of animations follow the same procedure, moving around is just an example. Other may be added later if they differ in one or more aspects.

# Moving around
A variable `player_moving_active` is set to `true` by the input-handler. Depending on the direction two variables `move_direction_x` and `move_direction_y` are set accordingly

    ‘Moving the left
    move_direction_x = -1
    move_direction_y = 0

    ‘Moving the right
    move_direction_x = 1
    move_direction_y = 0

    ‘Moving top
    move_direction_x = 0
    move_direction_y = -1
    ‘Moving bottom
    move_direction_x = 0
    move_direction_y = 1


## Collision-check - check event-condition
For moving around it is checked if the target-tile is legal to stand on. The variables `player_grid_x` and `player_grid_y` add up with `move_direction_`. The result is the coordinates of the target-tile.

### Check with map-tile-data

Tbc

### Check with extra-collision-map

Tbc

