The channel’s broadcaster, and if applicable, the bot they’re using to process commands through, are always considered to be a SuperUser, and cannot demote themselves. (Other SuperUsers can succeed temporarily, but they’ll be reinstated upon reloading the game.)
* `!bonusscore <username> <number>` - Able to give or take away points to/from anyone at will. Takes negative numbers if you need to penalize someone. (Note to lower-level users: it is unwise to attempt to use this command as a joke - if you try, you’ll get whatever points you designated taken away from yourself automatically.)
* `!reward <number>` - Able to set a defusal bonus if chat manages to disarm the current bomb. This is a pool, and will be split as evenly as possible between all users who contributed module solves to the bomb. This must be set manually during any bomb you want to have a bonus for, as it self-resets to 0 if the bomb explodes.
* `!reloaddata` - Capable of forcibly reloading all TP-related data.
* `!enabletwitchplays` // `!disabletwitchplays` - Able to enable or disable Twitch Plays in general for most users. (Some power levels can still use certain commands even if Twitch Plays is generally disabled for everyone else.)
 * `!enableinteractivemode` // `!disableinteractivemode` - Able to enable or disable the broadcaster’s ability to directly interact with the game via their mouse. (The broadcaster can also manually enable Interactive Mode by focusing the game window and hitting Esc.)
* `!solveunsupportedmodules` - Able to force-solve TP-unsupported modules when Twitch Plays is disabled.
* `!removesolvebasedmodules` - Able to force-solve modules whose active state depends on other modules being solved (Forget-Me-Not, Souvenir, Turn the Keys).
 * `!add <username> <level>` // `!remove <username> <level>` - Able to promote/demote anyone to/from any position, including making them another SuperUser.
* `!setmultiplier <multiplier>` - Able to set the time mode multiplier. (Minimum of 1.0, Maximum of 10.0)
* `!solvebomb` - Able to instantly solve ALL remaining modules present on the bomb, therefore defusing the bomb.
* `!runraw <full mission id>` - Able to run a mission by its exact FULL mission ID. Examples of Full mission IDs are `mod_TwitchPlays_tpFMNHell` or `mod_Multiple Centurion Bombs Fatality_Vx4_Button (The)` or `firsttime`.  Be sure you get the ID exactly right, and that ALL required mods for that mission are loaded, or the game will soft lock.
* `!restart` - Restarts the game by closing and reopening it. May not work perfectly when running with Steam.
* `!quit` - Closes the game.
* `!checkforupdates` - Checks to see if there is a new build of TP on Dropbox. Only applicable if you are using the Dropbox version of TP.
* `!update` - If there is an update available, installs it and restarts the game. Only applicable if you are using the Dropbox version of TP.
* `!leaderboard reset` - Resets all the information on the leaderboard.
* `!mimic command <player> <command>` - Makes it seem like another player ran the specified command. Only works with players of the same rank or lower.