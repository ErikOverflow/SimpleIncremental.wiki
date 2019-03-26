[Enemy Targeting](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyTargeting.cs) requires a **Collider2D** set as a trigger.

This script keeps track of the current enemy's primary target. This target is a public variable that can be read by dependent scripts like Enemy Movement and Enemy Attack Ranged.

There is one custom method for this script:
* .PlayerDied() _(removes the target and alerts listeners that the target has been lost)_
    * Note: This method triggered by a Game Event Listener subscribed to the Player Died event. This avoids coupling to the player's CharacterHealth script.

This script has 2 subscribable events:
* OnNewTargetAcquired _(invoked when a target enters the Collider2D trigger attached to the Game Object)_
* OnTargetLost _(invoked when the Player dies or leaves the range of the Collider2D trigger)_