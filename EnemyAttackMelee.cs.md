### Script: [EnemyAttackMelee.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyAttackMelee.cs)

***

##### Dependencies:

* [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealth.cs)

##### public Methods:

* None

##### public Events:

* None

##### Configurable Fields:

* **damage** - Damage dealt on attack
* **punchForce** - Force applied to target

##### General Overview:

Upon colliding with another object, **punchForce** is applied to the colliding object's RigidBody2d. Additionally, the colliding object's CharacterHealth takes damage via _.TakeDamage(**damage**)_.