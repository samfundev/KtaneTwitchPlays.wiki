Here you can find a list of all the commands that general users can do while Twitch Plays is active.

### Module Commands
All modules commands are prefixed by the ID of the module and then the command.
* `claim` - Claims a module so that only you can give it commands. Reverse this by doing `!<id> unclaim`. 
* `help` - Shows you information on the module including the manual and what commands you can give to interact with the module. `manual` is a synonym.
* `player` - Shows the person who claimed the module.
* `queue flip` - Flips the bomb when the module is solved. Can be reversed by doing `!<id> cancel bomb flip`.
* `show` - Focuses the module as if you were selecting it on a normal bomb for a few seconds.
* `take` - Requests that a module be unclaimed. The person who currently has the module claimed has one minute to issue a `!<id> mine` command, saying that they are still working on the module.
* `view` - Shows the module on one of the side cameras. Reverse this by doing `!<id> view`. Certain modules can also be pinned by adding the additional argument `pin` to end of the command. Reverse the view command by doing `<id> unview`.

### Bomb Commands
All bomb commands are prefixed by !bomb
* `drop` - Drops the bomb.
* `edgework` - Rotates the bomb so you can see the edges.
* `edgework 45` - Like !edgework, only the bomb rotates 45 degrees at a time.
* `edgework <side>` - Shows only `<side>` of the bomb.
* `flip` - Turns the bomb to the other side.  `turn` is a synonym.
* `hold` - Picks up the bomb.
* `time` - Displays the current time on the bomb.
* `timestamp` - Displays the time when the bomb was started.

### General Commands Available Always
* `profile` - 

### General Commands Only Available When Defusing
* `edgework` - Displays the edgework string.
* `edgework <string>` - Sets the edgework string.
* `find <string>` - Finds all modules that contain `<string>` in their name.
* `unclaimed` - Lists some modules that are claimed by other users.

### General Commands Only Available In The Setup Room
* `back` - Goes back to the setup room.
* `freeplay <command>`. Commands can be one of the following:
  * `drop` - Drops the freeplay briefcase.
  * `needy [on|off]` - Turns needy on and off.
  * `hardcore [on|off]` - Turns on hardcore mode.
  * `mods only [on|off]` - Turns the Mods Only key.
  * `start` - Starts a freeplay bomb.
  * `start <time> <modules> [hardcore] [needy] [vanilla | mods] - Starts a freeplay bomb with the requested characteristics.

* `run <size> <distribution>` - Runs a bomb with a `<size>` and `<distribution>`. Available distributions:
  * `vanilla` - Vanilla = 100%, Modded = 0%
  * `light` - Vanilla = 80%, Modded = 20%
  * `mixedlight` - Vanilla = 67%, Modded = 33%
  * `mixed` - Vanilla = 50%, Modded = 50%
  * `mixedheavy` - Vanilla = 33%, Modded = 67%
  * `heavy` - Vanilla = 20%, Modded = 80%
  * `mods` - Vanilla = 0%, Modded = 100%