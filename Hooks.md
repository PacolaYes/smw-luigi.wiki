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

### PowerUpDamage
*Hook format*: `addHook("PowerUpDamage", functionname)`<br>
*Function format*: `function(player_t player, mobj_t inflictor, mobj_t source, int damage, int damagetype)`<br>
Executes when Luigi's damaged. `player` is the player being damaged, `inflictor` is the Object that damaged it, and `source` is the Object responsible for the inflictor's existence. Note that `inflictor` and/or `source` may be `nil`, and should be checked for existence and validity before being accessed to prevent errors. If the function returns `true`, the default damage behavior is overridden; otherwise, it will be performed after executing the function. (could you notice i copied most of it from MobjDamage's wiki stuff :D)