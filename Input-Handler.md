The input-handler evaluates one variable and depending on the game-state triggers other functions and events.

Because i started with just moving around the variable in question is `direction`, but is also handles button-presses for other interactions then moving around.
Also the variable got a prefix, depending on which game it is adjacent to, f.e. `gameboy_rpg_player_`.

The value is set by the buttons on the HMI.
- Left: 1
- Right: 2
- Up: 3
- Down: 4
- A: 10
- B: 20
- Start: 30
- Select: 40

The input-handler is a case-select checking for this values.