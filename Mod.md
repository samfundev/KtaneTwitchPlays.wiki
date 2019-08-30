Ranks [[Mod]] and above ignore the claim cooldown but are still subject to the claim limit.

### Moderator Commands
* `!<id> view pin` - Pin priority to typical modules being viewed on the sidebars. (Special Note: There are certain modules that any user can pin)
* `!bomb detonate` - Detonate an active bomb at any time. (In case the bomb has softlocked for some reason)
* `!<id> unclaim` - Forcibly un-claim someone else’s module. (In case they’re misbehaving or have definitely disappeared)
* `!<id> assign <username>` - Directly assign a module to a user.
* `!<id> solved` - Change the color of a module’s ID tag to green to mark it as "solved".
* `!<id> mark` - The same as `!<id> solved` except that the tag becomes black.
* `!delq !<#>` - Removes the commands queued for module `<#>` in TP's built in solve queue no matter who typed them in.
* `!delq <#> solves` - Removes the commands queued for `<#>` solves in TP's built in solve queue no matter who typed them in.
* `!delqall` - Removes all commands queued for TP's built in solve queue no matter who typed them in.
* `!filledgework` - Fills the edgework in automatically for ALL bombs.
* `!run <mission_id>` - Runs a mission specified by the ID. Unlike `runraw`, you only have to specify the last part of the ID.  Forexample, if the mission is `mod_TwitchPlays_tpFMNHell`, then you only need to specify `tpFMNHell`  In this case, if you mistype the ID, or some of the required modules for the mission are not loaded, an error will be put into chat indicating what went wrong.
* `!enablecamerawall` - Adds 12 additional module view cameras in the middle portion of the screen.
* `!disablecamerawall` - Removes the 12 camera slots from the middle portion of the screen.  If any modules were view pinned in that portion, this view pin will be enforced onto one of the side view cameras.