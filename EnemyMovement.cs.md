##### Dependencies:

* (Event-Handler) [EnemyTargeting](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyTargeting.cs)
* (Initializer) [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)
* RigidBody2d

##### Methods:

* None

##### Events:

* None

##### Fields:

* **moveSpeed** - Units/second that the enemy can move
* **responseTime** - Maximum length of time it will take an enemy to respond to a direction change

##### General Overview:

This script listens to EnemyTargeting's _OnNewTargetAcquired_ and _OnTargetLost_ events, chasing towards acquired targets. If there is no target in range, _StopChasing()_ is called and the enemy stops moving.