##### Dependencies:

* (Method-caller) [EnemyStatsSystem](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyStatsSystem.cs)
* (Initializer-Optional1) [SpawnPoint](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/SpawnPoint.cs)
* (Initializer-Optional2) Configuration via inspector

##### Methods:

* _Awake()_ - This method is public specifically so that a custom editor can invoke it during edit mode. No other special reason.
* _Hook()_ - Initializes any components configured and attached to the same GameObject or its children.

##### Events:

* None

##### Fields:

* **enemyTemplate** - ScriptableObject template for the Enemy's base values.

##### General Overview:

The enemy hook initializes the enemy's components with baseline EnemyTemplate values. If a component is not attached, it is skipped (via a null check). This removes a dependency on having all other component types as required components (and therefore two-way dependencies).