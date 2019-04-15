##### Dependencies:

* [Trigger](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/Trigger.cs)
* [ObjectPooler](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/ObjectPooler.cs)

##### PublicMethods:


* _StartSpawning(GameObject go)_ - Currently public, should be protected instead. This is only needed by internal methods and derived classes.
* _SpawnObject()_ Spawns the configured **objectPrefab**. This can be overridden by a derived class to make a unique implementation.
* _SpawnEnemiesControl()_ Coroutine that spawns an object every **spawnDelay** seconds. Should be refactored to a more generic name.


##### Public Events:

* None

##### Inspector Fields:

* **objectPrefab** - Object that will be spawned.
* **maximumSpawns** - Maximum number of objects this Spawn Point can spawn
* **spawnDelay** - Seconds between spawn.
* **triggers** - Array of all triggers that can initiate spawning.

##### General Overview:

When a player collides with a configured trigger _StartSpawning_ is invoked. The basic SpawnPoint.cs spawns enemies every **spawnDelay** seconds, but this can be derived and the _SpawnObject()_ method can be overridden to spawn and configure any prefab object. It is reccommended to take advantage of the ObjectPooler.