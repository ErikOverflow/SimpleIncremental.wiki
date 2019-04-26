### Script: [CharacterLoot.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterLoot.cs)

***

##### Dependencies:

* (Event-Handler) [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealth.cs)

##### Methods:

* None

##### Events:

* None

##### Fields:

* **coins** - (deprecated) Coins dropped on death
* **items[]** - Possible character-specific items to be dropped
* **lootChance** - Chance of any item in the array to be dropped //ToDo - move lootchance to be item specific instead of character specific.

##### General Overview:

The CharacterHealth's OnDeath event triggers the dropping of loot.