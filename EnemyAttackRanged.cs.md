### Script: [EnemyAttackRanged.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyAttackRanged.cs)

***

##### Dependencies:

* EnemyTargeting
* [ObjectPooler](https://github.com/ErikOverflow/SimpleIncremental/wiki/ObjectPooler.cs)
* [Projectile](https://github.com/ErikOverflow/SimpleIncremental/wiki/Projectile.cs)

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

EnemyTargeting's _OnNewTargetAcquired_ triggers "StartFiring". _OnTargetLost_ triggers "StopFiring". While firing, the AttackRanged anim parameter is triggered every **reloadTime** seconds, launching a projectile towards EnemyTargeting's current target.