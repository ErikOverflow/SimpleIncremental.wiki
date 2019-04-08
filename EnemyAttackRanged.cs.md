##### Dependencies:

* (Method-caller) Animator with "AttackRanged" Trigger parameter
* (Initializer) [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)
* (Augment) [EnemyScaleByLevel](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyScaleByLevel.cs)
* (Targeting) [EnemyTargeting](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyTargeting.cs)
* (Object Pool) [ObjectPooler](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/ObjectPooler.cs)

##### Methods:

* _ShootProjectile()_ - Fires a projectile at the current target

##### Events:

* None

##### Fields:

* **projectileSprite**
* **damage**
* **falloffTime** - Time before the projectile disappears
* **maxPenetrations** - Maximum number of enemies this projectile can go through
* **projectileSpeed** - Speed of projectile at launch
* **reloadTime** - Time between enemy projectiles
* **projectilePrefab** - Prefab to be pulled from the ObjectPooler
* **layer** - Layer that the projectile will be launched from (because the Enemy Projectile layer doesn't interact with the Enemy layer, etc.)

##### General Overview:

EnemyHook initializes all fields except **projectilePrefab** and **layer** (these fields are configured via inspector). Then EnemyScaleByLevel augments the damage.

EnemyTargeting's _OnNewTargetAcquired_ triggers "StartFiring". _OnTargetLost_ triggers "StopFiring". While firing, the AttackRanged anim parameter is triggered every **reloadTime** seconds, launching a projectile towards EnemyTargeting's current target.