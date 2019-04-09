##### Dependencies:

* Collider2D set as a Trigger
* GameEventListener listening to the PlayerDied GameEvent

##### Methods:

* _PlayerDied()_ - Releases target if the player dies (So we don't have enemies humping a corpse)

##### Events:

* _OnTargetLost_ - Invoked when a target leaves the range of the Collider
* _OnNewTargetAcquired_ - Invoked when a target enters the range of the Collider

##### Fields:

* **target** - Current target

##### General Overview:

When a target enters the range of the Trigger Collider2D, the target is first checked to see if it has a CharacterHealth component, then it is set as the current **target**. Then _OnNewTargetAcquired_ is invoked. If and when that transform leaves the Trigger, _OnTargetLost_ is invoked. If the _PlayerDied()_ is called externally the target is also set to null and _OnTargetLost_ is invoked. The Physics collision matrix is configured to prevent Enemies from colliding with eachother, so we do not need to confirm that the collision contains anything beyond CharacterHealth.