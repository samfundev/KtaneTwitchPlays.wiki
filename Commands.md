Here you can find a list of all the commands that general users can do while Twitch Plays is active. 

There are three kinds of commands: Module Commands, Bomb Commands, and General Commands. Module Commands relate to a specific module and are preceded by the module's ID. For example, to claim module #17, type `!17 claim` in the Twitch chat. Bomb Commands address the bomb in general and are preceded by `!bomb`. For example, to flip the bomb, type `!bomb flip`. Finally, General Commands are preceded are preceded "!". For example, to display the edgework message, type "!edgework".

### Module Commands
* `claim` - Claim a module so that only you can give it commands. Reverse this by using the `unclaim` command.
* `help` - Show information on the module including the manual and what commands you can give to interact with the module.
* `player` - Shows the person who claimed the module.
* `queue flip` - Flips the bomb when the module is solved. Can be reversed by doing `!<id> cancel bomb flip`.
* `show` - Focuses the module as if you were selecting it on a normal bomb for a few seconds.
* `take` - Requests that a module be unclaimed. The person who currently has the module claimed has one minute to issue a `!<id> mine` command, to indicate that they are still working on the module.
* `view` - Shows the module on one of the side cameras. Reverse this by 

Here you can find a list of all the commands that general users can do while Twitch Plays is active.

There are three kinds of commands: Module Commands, Bomb Commands, and General Commands. Module Commands relate to a specific module and are preceded by the module's ID. For example, to claim module #17, type !17 claim in the Twitch chat. Bomb Commands address the bomb in general and are preceded by !bomb. For example, to flip the bomb, type !bomb flip. Finally, General Commands are preceded are preceded "!". For example, to display the edgework message, type "!edgework".
Module Commands

    claim - Claim a module so that only you can give it commands. Reverse this by using the unclaim command.
    help - Show information on the module including the manual and what commands you can give to interact with the module.
    player - Shows the person who claimed the module.
    queue flip - Flips the bomb when the module is solved. Can be reversed by doing !<id> cancel bomb flip.
    show - Focuses the module as if you were selecting it on a normal bomb for a few seconds.
    take - Requests that a module be unclaimed. The person who currently has the module claimed has one minute to issue a !<id> mine command, saying that they are still working on the module.
    view - Shows the module on one of the side cameras. Reverse this by doing !<id> view. Certain modules can also be pinned by adding the additional argument pin to end of the command. Reverse the view command by doing <id> unview.

Bomb Commands

    drop - Drops the bomb.
    edgework - Rotates the bomb so you can see the edges.
    edgework 45 - Like !edgework, only the bomb rotates 45 degrees at a time.
    edgework <side> - Shows only <side> of the bomb.
    flip - Turns the bomb to the other side. turn is a synonym.
    hold - Picks up the bomb.
    time - Displays the current time on the bomb.
    timestamp - Displays the time when the bomb was started.

General Commands Available Always

    profile <command> - Command can be one of the following:
        [disable <profile-name>] - Disable a profile.
        [enable <profile-name>] - Enable a profile.
        enabled - List enabled profiles.
        list - List all profiles that can be enabled/disabled.

General Commands Only Available When Defusing

    edgework [<string>] - If [<string>] is present, sets the edgework message. Otherwise, it displays the edgework message.
    find <string> - Finds all modules that contain <string> in their name.
    notes<n> [<string>] - If [<string>] is present, sets a note's message. Otherwise, it displays the note's message. <n> is a number between 1 and 4.
    unclaimed - Lists some modules that are claimed by other users.

General Commands Only Available In The Setup Room

    back - Goes back to the setup room.

    freeplay <command>. Sets parameters for freeplay bombs. Sending any command to the Freeplay binder automatically picks it up. Commands can be one of the following:
        bombs <number> - Sets the number of bombs.
        drop - Drops the freeplay briefcase.
        needy [on|off] - Turns needy on and off.
        hardcore [on|off] - Turns on hardcore mode.
        mods only [on|off] - Turns the Mods Only key.
        modules <number> - Sets the module count.
        start - Starts a freeplay bomb.
        start <time> <modules> [hardcore] [needy] [vanilla|mods] - Starts a freeplay bomb with the requested characteristics.
        time <time> - Sets the bomb time.

    binder <command> - Manipulate the bomb binder. Commands can be one of the following:
        drop - Drops the bomb binder.
        [down|up] - Selects the next/previous page.
        hold - Picks up the bomb binder. Binder must be held before doing other binder commands.
        select [<number>] - Selects the <number> entry on the current binder page.
        select [<text>] - Selects the first mission containing <text>.

    run <size> <distribution> - Runs a bomb with a <size> and <distribution>. Available distributions:
        vanilla - Vanilla = 100%, Modded = 0%
        light - Vanilla = 80%, Modded = 20%
        mixedlight - Vanilla = 67%, Modded = 33%
        mixed - Vanilla = 50%, Modded = 50%
        mixedheavy - Vanilla = 33%, Modded = 67%
        heavy - Vanilla = 20%, Modded = 80%
        mods - Vanilla = 0%, Modded = 100%

doing `!<id> view`. Certain modules can also be pinned by adding the additional argument `pin` to end of the command. Reverse the view command by doing `<id> unview`.

### Bomb Commands
* `drop` - Drops the bomb.
* `edgework` - Rotates the bomb so you can see the edges.
* `edgework 45` - Like !edgework, only the bomb rotates 45 degrees at a time.
* `edgework <side>` - Shows only `<side>` of the bomb.
* `flip` - Turns the bomb to the other side.  `turn` is a synonym.
* `hold` - Picks up the bomb.
* `time` - Displays the current time on the bomb.
* `timestamp` - Displays the time when the bomb was started.

### General Commands Available Always
* `profile <command>` - Command can be one of the following:
  * `[disable <profile-name>]` - Disable a profile.
  * `[enable <profile-name>]` - Enable a profile.
  * `enabled` - List enabled profiles.
  * `list` - List all profiles that can be enabled/disabled.

### General Commands Only Available When Defusing
* `edgework [<string>]` - If `[<string>]` is present, sets the edgework message. Otherwise, it displays the edgework message.
* `find <string>` - Finds all modules that contain `<string>` in their name.
* `notes<n> [<string>]` - If `[<string>]` is present, sets a note's message. Otherwise, it displays the note's message. `<n>` is a number between 1 and 4.
* `unclaimed` - Lists some modules that are claimed by other users.

### General Commands Only Available In The Setup Room
* `back` - Goes back to the setup room.
* `freeplay <command>`. Sets parameters for freeplay bombs. Sending any command to the Freeplay binder automatically picks it up. Commands can be one of the following:
  * `bombs <number>` - Sets the number of bombs.
  * `drop` - Drops the freeplay briefcase.
  * `needy [on|off]` - Turns needy on and off.
  * `hardcore [on|off]` - Turns on hardcore mode.
  * `mods only [on|off]` - Turns the Mods Only key.
  * `modules <number>` - Sets the module count.
  * `start` - Starts a freeplay bomb.
  * `start <time> <modules> [hardcore] [needy] [vanilla|mods]` - Starts a freeplay bomb with the requested characteristics.
  * `time <time>` - Sets the bomb time.
* `binder <command>` - Manipulate the bomb binder. Commands can be one of the following:
  * `drop` - Drops the bomb binder.
  * `[down|up]` - Selects the next/previous page.
  * `hold` - Picks up the bomb binder. Binder must be held before doing other binder commands.
  * `select [<number>]` - Selects the `<number>` entry on the current binder page.
  * `select [<text>]` - Selects the first mission containing `<text>`.

* `run <size> <distribution>` - Runs a bomb with a `<size>` and `<distribution>`. Available distributions:
  * `vanilla` - Vanilla = 100%, Modded = 0%
  * `light` - Vanilla = 80%, Modded = 20%
  * `mixedlight` - Vanilla = 67%, Modded = 33%
  * `mixed` - Vanilla = 50%, Modded = 50%
  * `mixedheavy` - Vanilla = 33%, Modded = 67%
  * `heavy` - Vanilla = 20%, Modded = 80%
  * `mods` - Vanilla = 0%, Modded = 100%