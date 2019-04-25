### Script: [Projectile.cs](example.com)

***

##### Dependencies:

* None

##### Methods:

* _Launch(Vector2 direction, Sprite \_sprite, int \_damage, float \_falloffTime, int \_maxPenetrations, float \_speed)_ - Initializes projectile with the specified parameters and launches it in the Vector2 direction

##### Public Events:

* None

##### Public Fields:

* None

##### General Overview:

The projectile is self-responsible after being launched. To prime a projectile, one is instantiated and placed on the correct layer to prevent it from causing friendly fire. _Note: this is done by configuring the project's Physics2D matrix_. Once primed, the projectile is launched by invoking the _Launch(...)_ method. Object pooling is optional, but projectiles are most commonly the most newly instantiated Game Objecte in many games. It is a good idea to implement Object Pooling, especially in bullet-hell style games.