### SpinJumpSpecial
*Hook format*: `addHook("SpinJumpSpecial", functionname)`<br>
*Function format*: `function(player_t player)`<br>
Executes when a player uses the spinjump. `player` is the player in question. Returning `true` will override the player's spinjump, and returning `false`/`nil` will run the function alongside the spinjump.

### PSpeedHandle
*Hook format*: `addHook("PSpeedHandle", functionname)`<br>
*Function format*: `function(player_t player)`<br>
Executes once per tic as p-speed is being handled. `player` is the player in question. Returning `true` will override anything p-speed related.

### ChangeState
*Hook format*: `addHook("ChangeState", functionname)`<br>
*Function format*: `function(player_t player, int oldstate, int newstate)`<br>
Executes when Luigi's state changes, an example being when you're going from land to underwater. `player` is the player in question, while `oldstate` is the state you were in and `newstate` the state you're going to. Returning `true` will force the state to change, and `false` will force the state to not do so.