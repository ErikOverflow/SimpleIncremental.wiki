##### Dependencies:

* (Initializer) [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)
* (Augment) [EnemyScaleByLevel](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyScaleByLevel.cs)
* (Event-Handler) RigidBody2d & Collider2d
* (Configuration) Objects that can take damage must currently have a "Player" tag, a CharacterHealth component, a Collider2d, and a RigidBody2d that interacts with the Enemy layer. //ToDo - Change to selectable option in inspector rather than hardcoded string.

##### Methods:
* None

##### Events:
* None

##### Fields:

* **damage** - Damage dealt on attack
* **punchForce** - Force applied to target

##### General Overview:

Upon collision with this GameObject's RigidBody2D, **punchForce** is applied the colliding object's RigidBody2d. Additionally, the colliding object's CharacterHealth takes damage via _.TakeDamage(**damage**)_.