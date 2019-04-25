### Script: [PoolableObject.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PoolableObject.cs)

***

##### Dependencies:

* (Two-way dependency) [ObjectPooler](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/ObjectPooler.cs)

##### PublicMethods:

* None

##### Public Events:

* None

##### Public Fields:

* **prefab** - Prefab object used to create this gameObject

##### General Overview:

This script is attached to any gameObject that should be released to the ObjectPool upon death. The ObjectPool automatically adds a PoolableObject component to any objects it instantiates. When an object is disabled while having an active PoolableObject component it is added back to the ObjectPool automatically.