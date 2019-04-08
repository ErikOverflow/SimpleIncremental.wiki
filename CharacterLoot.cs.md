##### Dependencies:

* (Initializer) [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/e288fa525b0070301e381a24e1287d420afe93fc/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)
* (Augment) [EnemyScaleByLevel](https://github.com/ErikOverflow/SimpleIncremental/blob/e288fa525b0070301e381a24e1287d420afe93fc/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyScaleByLevel.cs)
* (Event-Handler) [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/blob/1ce03c814794101af51c1452beca633988bd9fdd/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs)
* (Object Pool) [ObjectPooler](https://github.com/ErikOverflow/SimpleIncremental/blob/1ce03c814794101af51c1452beca633988bd9fdd/Simple%20Incremental/Assets/Scripts/Monobehaviours/ObjectPooler.cs)

##### Methods:

* None

##### Events:

* None

##### Fields:

* **coins** - (deprecated) Coins dropped on death
* **items[]** - Possible character-specific items to be dropped
* **lootChance** - Chance of any item in the array to be dropped //ToDo - move lootchance to be item specific instead of character specific.

##### General Overview:

Items and droprate are determined by the EnemyHook. After the items are initialized, they are augmented by the EnemyScaleByLevel script. The CharacterHealth's OnDeath event triggers the dropping of loot.