Ranks [[Mod]] and above ignore the claim cooldown but are still subject to the claim limit.
* `!<id> view pin` - Pin priority to typical modules being viewed on the sidebars. (Special Note: There are certain modules that any user can pin)
* `!add <username> <power>` // `!remove <username> <power>` - Promote lower-ranked users to [[NoPoints]] or [[Defuser]], or demote existing ones back to User by taking their powers away (they cannot Mod anyone).
* `!bomb detonate` - Detonate an active bomb at any time. (In case the bomb has softlocked for some reason)
* `!<id> unclaim` - Forcibly un-claim someone else’s module. (In case they’re misbehaving or have definitely disappeared)
* `!<id> assign <username>` - Directly assign a module to a user.
* `!<id> solved` - Change the color of a module’s ID tag to green to mark it as "solved".
* `!<id> mark` - The same as `!<id> solved` except that the tag becomes black.
* `!delq !<#>` - Removes the commands queued for module `<#>` in TP's built in solve queue no matter who typed them in.
* `!delq <#> solves` - Removes the commands queued for `<#>` solves in TP's built in solve queue no matter who typed them in.
* `!delqall` - Removes all commands queued for TP's built in solve queue no matter who typed them in.
* `!filledgework` - Fills the edgework in automatically for ALL bombs.
* `!timemode` - Turns on/off time mode. When time mode is on, the initial time is 5 minutes, and the initial multiplier is 9.0  Upon solving a module, the time goes up by multiplier * module score seconds. The multiplier is then bumped up by 0.1, up to a max of 10.0.   Upon getting a strike, the time is reduced by the greater of 25% of the time remaining, or 15 seconds. The multiplier is reduced by 1.5, down to a minimum of 1.0. The strike count for the bomb is then reset back to 0.
* `!run <mission_id>` - Runs a mission specified by the ID. Unlike `runraw`, you only have to specify the last part of the ID.  Forexample, if the mission is `mod_TwitchPlays_tpFMNHell`, then you only need to specify `tpFMNHell`  In this case, if you mistype the ID, or some of the required modules for the mission are not loaded, an error will be put into chat indicating what went wrong.