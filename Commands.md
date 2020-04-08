# Documentation Moved
The new documentation for commands can be found here: https://samfun123.github.io/KtaneTwitchPlays/

This documentation is being kept around until everything here has been moved to the new documentation.

***

Here you can find a list of all the commands that normal users can do while Twitch Plays is active. It does not include commands specific to certain modules. For those, use the `!<module-id> help` command.

There are three kinds of commands: Module Commands, Bomb Commands, and General Commands. 
* Module Commands relate to a specific module and are preceded by `!` and the module's ID. For example, to claim module #17, type `!17 claim` in the Twitch chat. 
* Bomb Commands address the bomb in general and are preceded by `!bomb`. For example, to flip the bomb, type `!bomb flip`. 
* General Commands are preceded are preceded by `!`. For example, to display the edgework message, type `!edgework`.

### Module Commands
* `!claim` - Claim a module so that only you can give it commands.
* `!unclaim` - Use the ID of a currently claimed module to remove it from your claims.
* `!unclaim all` - Unclaim all modules you currently have claimed. 
* `!claimany` - Claim a random module on the bomb. This command excludes Forget Me Not, Forget Everything, Turn The Key, Turn The Keys and Souvenir modules. These cannot be claimed by this command.
* `!claimall` - Adds every module on the bomb to a hidden claim queue. Whenever your currently claimed modules are below the maximum limit, a new module from the list is added to your claims.
* `!help` - Show information on the module including the manual and what commands you can give to interact with the module.
* `!player` - Show the person who claimed the module.
* `!queue flip` - Flip the bomb when the module is solved. Can be reversed by doing `!<id> cancel bomb flip`.
* `!show` - Focus the module as if you were selecting it on a normal bomb for a few seconds.
* `!take` - Request that a module be unclaimed. The person who currently has the module claimed has one minute to issue a `!<id> mine` command, to indicate that they are still working on the module.
* `!view` - Show the module on one of the side cameras. Reverse this by doing `!<id> view`. Certain modules can also be pinned by adding the additional argument `pin` to end of the command. Reverse the view command by doing `<id> unview`.
* `!claimview` - Combines `claim` and `view` into one command. Reverse the command with `<id> unclaimview`
* `!zoom [<time>] [<command>]` - expands the side camera into the middle of the screen for the specified time. The default is 2 seconds. A long delay can be cancelled with `!cancel`. You can chain this command with a module command and/or `tilt` to perform the action while zoomed, but you cannot specify both a time and module command. Example: `!<id> zoom cycle 1` for Passwords.
* `!superzoom [<factor>] [<x>] [<y>] [<duration>]`  - like the zoom command above, this command allows you to customize a zoom.
* `!tilt [u|d|l|r|<angle>] [<command>]` - tilts the view of the module to look at the specified side (downward side by default). Tilt diagonally by specifying two directions or an angle in degrees (0 shows the upward side).

### Bomb Commands
* `!drop` - Drops the bomb.
* `!edgework` - Rotate the bomb so you can see the edges.
* `!edgework 45` - Like !edgework, only the bomb rotates 45 degrees at a time.
* `!flip` - Flip the bomb to the other side.
* `!hold` - Pick up the bomb.
* `!log` - Provide a link to the log file. Only works between bombs.
* `!<side>` - Show `<side>` of the bomb.
* `!status` - Shows information about the status of the bomb, including solves and total module count.
* `!time` - Display the current time on the bomb.
* `!timestamp` - Display the time when the bomb was started.

### General Commands Available Always
* `!profile <command>` - Command can be one of the following:
  * `disable <profile-name>` - Disable a profile.
  * `enable <profile-name>` - Enable a profile.
  * `enabled` - List enabled profiles.
  * `list` - List all profiles that can be enabled/disabled.
* `!timemode` - Enables/disables Time Mode.
* `!zenmode` - Enables/disables Zen Mode.

### General Commands Only Available When Defusing
* `!claims` - Display a list of the modules you've got claimed.
* `!edgework [<string>]` - If `[<string>]` is present, set the edgework message. Otherwise, display the edgework message.
* `!find <string>` - Find all modules that contain `<string>` in their name. Find multiple modules by separating the names with `;`.
* `!notes<n> [<string>]` - If `[<string>]` is present, set a note's message. Otherwise, display the note's message. `<n>` is a number between 1 and 4.
* `!notes<n>append <string>` - Appends `<string>` to the note's message.
* `!notes<n>clear` - Clears the specified notes message.
* `!unclaimed` - List some modules that are not claimed by other users.
* `!bomb endzenmode` - Detonates the current Zen Mode bomb.
* `!q !<#> <command>` - Adds the command to the solve queue.
* `!q <name> !<#> <command>` - Adds the command to the solve queue and gives it a name.
* `!unq !<#>` - Removes your own commands for module `<#>` from the solve queue.
* `!unq <name>` - Removes the named command from the solve queue.
* `!unqall` - Removes all of your own commands from the solve queue.
* `!call` - Calls the next unnamed command in the solve queue to be executed. (Recommended be used by whoever is in charge of module needing queue)
* `!call <name>` - Calls the specified named command in the solve queue to be executed. (Recommended be used by whoever is in charge of module needing queue)
* `!callall` - Calls all commands currently in the solve queue to be executed. (Recommended be used by whoever is in charge of module needing queue)
* `!listq` - Lists your own commands currently queued in the solve queue.
* `!listq !<#>` - Lists your own commands for module `<#>` queued in the solve queue.
* `!listq <name>` - Shows the named command queued in the solve queue.
* `!listqall` - Lists everything in the solve queue.

### General Commands Only Available In The Setup Room
* `!back` - Go back to the setup room.
* `!freeplay <command>`. Set parameters for freeplay bombs. Sending any command to the Freeplay binder automatically picks it up. Commands can be one of the following:
  * `bombs <number>` - Set the number of bombs.
  * `drop` - Drop the freeplay briefcase.
  * `needy [on|off]` - Turn needy on and off.
  * `hardcore [on|off]` - Turn on hardcore mode.
  * `mods only [on|off]` - Turn the Mods Only key.
  * `modules <number>` - Set the module count.
  * `start` - Start a freeplay bomb.
  * `start <time> time <modules> modules [hardcore] [needy] [vanilla|mods]` - Start a freeplay bomb with the requested characteristics.
  * `time <time>` - Set the bomb time.
* `!binder <command>` - Manipulate the bomb binder. Commands can be one of the following:
  * `drop` - Drop the bomb binder.
  * `[down|up]` - Select the next/previous page.
  * `hold` - Pick up the bomb binder. Binder must be held before doing other binder commands.
  * `select [<number>]` - Select the `<number>` entry on the current binder page.
  * `select [<text>]` - Select the first mission containing `<text>`.
* `!elevator [<command>]` - If `<command>` is present, sets the elevator state according to that command, the the elevators current state is pasted to chat. If Elevator mode is on, the Maximum bomb size is 54 modules.
  * `on` - Turns on Elevator mode.
  * `off` - Turns off Elevator mode.
  * `toggle` - Toggles Elevator mode.

* `!run <size> <distribution>` - Run a bomb with a `<size>` and `<distribution>`. Common sizes are 23, 31, 49, 71, and 101. Available distributions:
  * `vanilla` - Vanilla = 100%, Modded = 0%
  * `extralight` - Vanilla = 90%, Modded = 10%
  * `light` - Vanilla = 80%, Modded = 20%
  * `mixedlight` - Vanilla = 67%, Modded = 33%
  * `mixed` - Vanilla = 50%, Modded = 50%
  * `mixedheavy` - Vanilla = 33%, Modded = 67%
  * `heavy` - Vanilla = 20%, Modded = 80%
  * `extraheavy` - Vanilla = 10%, Modded = 90%
  * `mods` - Vanilla = 0%, Modded = 100%