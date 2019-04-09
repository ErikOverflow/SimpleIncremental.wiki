##### Dependencies:

* (Method-caller) [SpawnPoint](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/SpawnPoint.cs)
* (Method-caller Optional) Self from _Start()_
* [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)

##### Methods:

* _Awake()_ & _Start()_- Exposed to the editor to allow Edit-Time calculation. Not used during runtime.
* _ApplyAugments()_ - Initiliazes all of the enemy GameObject's components.

##### Events:

* None

##### Fields:

* None

##### General Overview:

_ApplyAugments()_ is triggered either by the _Start()_ method of an object that is placed from via Unity's Editor, or via the SpawnPoint's _SpawnObject()_ method. First this method resets the enemy's baseline values via EnemyHook's _Hook()_, then it applies StatAugments in order of priority. StatAugments are not required.