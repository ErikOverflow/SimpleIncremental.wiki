### Script: [Projectile.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/Projectile.cs)

***

##### Dependencies:

* None

##### Methods:

* _Launch(Vector2 direction, Sprite \_sprite, int \_damage, float \_falloffTime, int \_maxPenetrations, float \_speed)_ - Initializes projectile with the specified parameters and launches it in the Vector2 direction

##### Public Events:

* None

##### Configurable Fields:

* None

##### General Overview:

Once a projectile has been created, it is typically placed on a projectile layer to prevent it from causing friendly fire. _Note: this is done by configuring the project's Physics2D matrix_. The projectile is launched by invoking the _Launch(...)_ method. Object pooling is optional, but recommended. This is especially true in bullet-hell style games.