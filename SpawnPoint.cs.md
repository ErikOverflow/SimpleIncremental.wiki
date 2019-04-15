##### Dependencies:

* [Trigger](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/Trigger.cs)

##### PublicMethods:


* _StartSpawning(GameObject go)_ - Currently public, should be protected instead. This is only needed by internal methods and derived classes.
* _SpawnObject()_ Spawns the configured **objectPrefab**. This can be overridden by a derived class to make a unique implementation.
* _SpawnEnemiesControl()_ Coroutine that spawns an object every **spawnDelay** seconds. Should be refactored to a more generic name.


##### Public Events:

* None

##### Inspector Fields:

* **objectPrefab** - Object that will be spawned.

_TODO: Continue documentation_

##### General Overview:

General idea of how the script works. Does not detail the dependencies.