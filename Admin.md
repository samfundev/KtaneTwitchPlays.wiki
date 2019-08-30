Admins are __always__ able to interact with the Mission Binder and the Free Play Briefcase, even if Twitch Plays at large or that feature specifically is otherwise disabled for others’ use. Administrators also inherit all commands from the Moderator role.

### Administrator Commands
* `!bomb add time <time>` // `!bomb subtract time <time>` - Able to add or subtract time to/from the bomb. If you wish to for example add 2 days, 3 hours, 12 minutes, 33.512 seconds, use !bomb add time 2d 3h 12m 33s 512ms.
* `!bomb set time <time>` - Able to directly set the time to a specific time.
* `!bomb add strikes <strikes>` // `!bomb remove strikes <strikes>` - Able to add/subtract strikes to/from the bomb.  Note. If the number of strikes added is greater than or equal to the strikes remaining, the bomb will detonate instantly.
* `!bomb set strikes <strikes>` - Able to set the current strike count directly.
* `!bomb add strikelimit <count>` // `!bomb remove strikelimit <count>` - Able to add/subtract the number of strikes the bomb can take before exploding.  Note. If the strike limit is lowered to the exact number of strikes present on the bomb, the bomb will detonate instantly.
* `!bomb set strikelimit <count>` - Sets the number of strikes the bomb can take before exploding.
* `!<id> solve` - Able to instantly solve a single bomb module by its ID. 
* `!setmultiplier <n>` - Sets the current bomb's time multiplier. (Minimum of 1.0, Maximum of 15.0)