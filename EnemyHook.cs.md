### Script: [EnemyHook.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)

***

##### Dependencies:

* [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealth.cs)
* [CharacterLoot](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterLoot.cs)
* [EnemyAttackMelee](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyAttackMelee.cs)
* [EnemyAttackRanged](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyAttackRanged.cs)
* [EnemyExperience](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyExperience.cs)
* [EnemyMovement](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyMovement.cs)

##### Public Methods:

* _Awake()_ - This method is public specifically so that a custom editor can invoke it during edit mode. No other special reason.
* _Hook()_ - Initializes any components configured and attached to the same GameObject or its children.

##### Public Events:

* None

##### Configurable Fields:

* **enemyTemplate** - ScriptableObject template for the Enemy's base values.

##### General Overview:

If a component is not attached, it is skipped. This removes component dependency (if the component is not attached to the GameObject, it is simply ignored), but does not remove the dependency on the script existing in any project that implements this.