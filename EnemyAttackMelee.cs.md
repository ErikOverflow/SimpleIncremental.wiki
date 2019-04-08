##### Dependencies:

* (Initializer) [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)
* (Augment) [EnemyScaleByLevel](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyScaleByLevel.cs)
* (Event-Handler) RigidBody2d & Collider2d
* (Configuration) Objects that can take damage must have a "Player" tag, a CharacterHealth component, a Collider2d, and a RigidBody2d that interacts with the Enemy layer. //ToDo - Change tag functionality to selectable option in inspector rather than a hardcoded string. Alternatively, modify phsyics matrix to only allow interaction with player layer.

##### Methods:
* None

##### Events:
* None

##### Fields:

* **damage** - Damage dealt on attack
* **punchForce** - Force applied to target

##### General Overview:

**Damage** and **punchForce** are initialized via the EnemyHook, and augmented by the EnemyScaleByLevel script.
Upon colliding with another object, **punchForce** is applied to the colliding object's RigidBody2d. Additionally, the colliding object's CharacterHealth takes damage via _.TakeDamage(**damage**)_.