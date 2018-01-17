Here you can find a list of all the commands that general users can do while Twitch Plays is active.

### Module Commands
All modules commands are prefixed by the ID of the module and then the command.
* `claim` - Claims a module so that only you can give it commands. Reverse this by doing `!<id> unclaim`. 
* `help [html|pdf]` - Shows you information on the module including the manual and what commands you can give to interact with the module. If `html` or `pdf` is specified, then it gives you a link to the HTML or PDF file.
* `show` - Focuses the module as if you were selecting it on a normal bomb for a few seconds.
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

### General Commands Only Available Between Bombs
* `back` - Goes back to the setup room.
* `run <size> <distribution>` - Runs a bomb with a `<size>` and `<distribution>`. Available distributions:
  * `vanilla` - Vanilla = 100%, Modded = 0%
  * `light` - Vanilla = 80%, Modded = 20%
  * `mixedlight` - Vanilla = 67%, Modded = 33%
  * `mixed` - Vanilla = 50%, Modded = 50%
  * `mixedheavy` - Vanilla = 33%, Modded = 67%
  * `heavy` - Vanilla = 20%, Modded = 80%
  * `mods` - Vanilla = 0%, Modded = 100%
