[Enemy Targeting](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyTargeting.cs) requires a **Collider2D **set as a trigger.

This script keeps track of the current enemy's primary target. This target is a public variable that can be read by dependent scripts like Enemy Movement and Enemy Attack Ranged.

There is one custom method for this script:
* .PlayerDied() (removes the target and alerts listeners that the target has been lost)

This script has 2 subscribable events:
* OnNewTargetAcquired (invoked when a target enters the Collider2D trigger attached to the Game Object)
* OnTargetLost (invoked when the Player dies or leaves the range of the Collider2D trigger)