##### Dependencies:

* (Method-caller/Initializer) [WeaponRangedController](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/WeaponRangedController.cs) or [EnemyAttackRanged](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyAttackRanged.cs)
* (Instantiator) [ObjectPooler](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/ObjectPooler.cs)

##### Methods:

* _Launch(Vector2 direction, Sprite \_sprite, int \_damage, float \_falloffTime, int \_maxPenetrations, float \_speed)_ - Initializes projectile with the specified parameters and launches it in the Vector2 direction

##### Public Events:

* None

##### Public Fields:

* None

##### General Overview:

The projectile is self-responsible after being launched. To prime a projectile, one is pulled from the object pooland placed on the correct layer (Player Weapon or Enemy Weapon) to prevent it from causing friendly fire. _Note: the project's Physics2D matrix is configured to achieve this_. Once primed, the projectile is launched by invoking the _Launch(...)_ method. Object pooling is optional, but projectiles are most commonly the most newly instantiated Game Objecte in many games. It is a good idea to implement Object Pooling, especially in bullet-hell style games.