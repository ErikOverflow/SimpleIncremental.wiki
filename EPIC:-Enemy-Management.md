# Features

### Spawning enemies

_TODO: Document triggers_

Dependencies:
* Trigger
* Object Pooler (optional)

Methods:
* Start Spawning
* Spawn Object (Virtual, can be extended or overwritten by derived class)

Events:
* None

Configurable Fields:
* Triggers
* Spawn Delay
* Maximum Spawns
* Object Prefab (object to spawn)

[Spawn Point](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/SpawnPoint.cs) listens to a list of **Trigger**s. When a trigger is pressed, _Start Spawning_ initiates the _Spawn Enemies Control_ coroutine.

Every _Spawn Delay_ seconds the coroutine runs the _Spawn Object_ method. This pulls an _Enemy_ prefab from the **Object Pooler** and initializes its values based on the **Spawn Point**'s _Enemy Template_ field, then it sets the enemy as active. The _Spawn Object_ method is virtual method that enables you to override and customize your own spawning solution while still keeping the core functionality. An example of this can be found in [Spawn Point Random Borders](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/SpawnPointRandomBorders.cs) that spawns enemies at the edge of the screen "Space Invader" style.

Once a spawner has started spawning enemies, it can only be stopped two ways: it has spawned its maximum number of enemies, the gameObject is deactivated/destroyed.

***


### Enemy Attack Ranged

_TODO: Document Enemy Targeting_

<details><summary>Requirements</summary>

**Requirements**

Enemies can attack 2 ways: Melee and Ranged.

1. Ranged - damage is dictated by 2 things:
    1. Ranged Attack damage.
    2. Attack frequency.

2. Melee - damage is dictated by:
    1. Melee Attack damage
    2. Additionally, melee attacks give knockback.

</details>

Dependencies:
* Enemy Targeting
* Object Pooler (optional)
* Projectile

Methods:
* Start Firing
* Stop Firing

Events:
* None

Configurable Fields:
* Projectile Sprite
* Damage
* Fall Off Time (time in seconds before projectile disappears)
* Max Penetrations (number of enemies a single projectile can hit before disappearing)
* Projectile Speed
* Reload Time
* Projectile Prefab
* Layer (layer that the projectile should be instantiated on. i.e. Enemy Projectile)

[Enemy Attack Ranged](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyAttackRanged.cs) listens to **Enemy Targeting**'s events to know whether to shoot or stop shooting. _OnNewTargetAcquired_ triggers the _Start Firing_ method, and _OnTargetLost_ triggers the _Stop Firing_ method.

The _Attack_ coroutine runs continuously after _Start Firing_, shooting a projectile every cycle with a WaitForSeconds delay. The cycle delay is determined by the _Reload Time_ field.

To shoot a [Projectile](#Projectiles): a projectile prefab is pulled from the **Object Pooler**, configured, and then launched.

_Note: In this project, the **Enemy Hook** configures most of the fields for this class._

***

### Eenmy Attack Melee

Dependencies:
* None

Methods:
* None

Events:
* None

Configurable Fields:
* Damage
* Punch Force (knockback force applied to object who is hit)

[Enemy Attack Melee](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyAttackMelee.cs) is simply a collider that deals damage to any **Character Health** components it collides with. A knockback force is applied to both the target and this object's rigidbodies if they exist.

_Note: In this project, the **Enemy Hook** configures most of the fields for this class._

***

### Projectiles

_TODO: Document Object Pooler_

Dependencies:
* None

Methods:
* Launch

Events:
* None

Configurable Fields:
* None

[Projectile](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/Projectile.cs) is a generic class that deals damage to any **Character Health** components that overlap its trigger collider throughout its lifetime. In order for another class to use projectiles it only needs access to the _Launch_ method. This allows any class to instantiate a Projectile prefab and launch it with parameters that affect its damage, speed, lifetime, etc. Projectiles do not need to be object pooled, but projectiles are typically the most commonly created and destroyed items in this game. As a result, it is recommended to not instantiate projectiles as standalone objects, but instead from a prefab through the **Object Pooler**.

Projectiles are not type-specific, meaning the projectile pool is shared by enemies/players alike. The projectile layer and the physics matrix determines what entities it can interact with. This prevents enemy projectiles from damaging other enemies, and player projectiles from damaging other players.

***

### Enemy On-Hit effects

**Version 1.0**

A script CharacterHealthEffect subscribes to the CharacterHealth.HealthChanged event and plays a particle system when health changes.

Depends directly on CharacterHealth and a ParticleSystem being attached and configured to the GameObject.

Author: Raganvald

***

### Enemy Scaling by Level

**Version 1.0**

Dependencies:
* Enemy Stats System
* Character Level

Methods:
* Augment (overrides Stat Augment)

Events:
* None

Configurable Fields:
* Ramp
* Gate
* Gate Jump

[Enemy Scale By Level](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyScaleByLevel.cs) derives from the abstract class **Stat Augment** and is attached to the Enemy GameObject. This allows the Enemy Stats System to run it whenever _ApplyAugments()_ is invoked.

Scaling follows a linear difficulty increase for each level (Ramp). After a specified number of levels (Gate) the linear component resets back to 0 and instead the difficulty difficulty jumps by a larger number (Gate Jump). A multiplier is created from this method and multiplied by the stats specified in Scale By Enemy Level (Gold Drop and Character Health).

Difficulty multiplier equation: multiplier = (_level_ % **gate**) * **Ramp** + (**GateJump** ^ Floor(_level_ / **gate**))

Multiplier for the first 10 levels assuming Gate = 5, Ramp = 0.1, and Gate Jump = 2:

| Level 	| Multiplier 	|
|-------	|------------	|
| 1     	| 1.1        	|
| 2     	| 1.2        	|
| 3     	| 1.3        	|
| 4     	| 1.4        	|
| 5     	| 2.0        	|
| 6     	| 2.1        	|
| 7     	| 2.2        	|
| 8     	| 2.3        	|
| 9     	| 2.4        	|
| 10    	| 4          	|

This is an initial implementation of leveling and will likely be deprecated for a more elegant solution in the future.

_Note: In this project, the **Enemy Hook** configures most of the fields for this class._

Author: ErikOverflow

***

### Enemy Movement

<details><summary>Requirements</summary>

* Enemies should stand still when there are no targets. If there is a current target, the enemy should begin moving and continue moving at a configurable move speed.

* Enemies should not have immediate response times. They should have a configurable delay in changing their movement direction.

</details>

Dependencies:
* Enemy Targeting

Methods:
* Stop Chasing
* Start Chasing
* Chase Target

Events:
* None

Configurable Fields:
* Move Speed
* Response Time

[Enemy Movement](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyMovement.cs) reads its target from **Enemy Targeting**. **Enemy Movement** also subscribes to **Enemy Targeting**'s _OnNewTargetAcquired_ and _OnTargetLost_ events to trigger _Start ****Chasing_ and _Stop Chasing_.

_ChaseTarget()_ is a coroutine that runs every _Response Time_ seconds and redirects the enemy towards its target.

<details><summary>Past Versions</summary>
**Version 0.1**

Movement.cs is a Monobehaviour with inspector configurable **target** and **terminationDistance**. Any GameObject with a Movement script attached can be triggered to start movement by calling movementComponent.StartMovement(). The enemy will continue to move until it reaches the terminationDistance from its target. It will then invoke the OnMovementFinished event.

**--Outstanding Bug: Prefabs cannot target a transform unless they are placed in a scene. Cannot spawn enemies with a target. I (Erik) was wrong on making this configurable. Will need to find and set target to chase during runtime (during Awake, Start, or OnEnable).**

--Should not require ongoing updates as other code changes. This has no upward or sibling dependencies.

--Possible future iterations: Use rigidbody2D and colliders with a velocity to automatically stop movement upon collision with player.

Author: Voley

</details>

***

### Dynamic Enemies (Enemy Stats System and Enemy Hook)

**Version 1.0**

All enemy initialization logic is now controlled by an [Enemy Stats System](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyStatsSystem.cs), an [Enemy Hook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs), and a series of [Stat Augment](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Abstracts/StatAugment.cs)s. The **Enemy Stats System** contains a reference to the **Enemy Hook** and all **Stat Augment** components (ordered by priority) attached to the enemy. 

[Enemy Template](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/ScriptableObjects/EnemyTemplate.cs)s contain a Sprite, Name, and any "base data" for the Enemy's stats.

When "ApplyAugments" is invoked from the StatsSystem, the EnemyHook will use the template populate all of the base stats for that enemy. Then augments are run in order of priority on the stats to "augment" them to their final state. Augments can also be applied outside of runtime by clicking the "ReCalculate Stats" button on the EnemyStatsSystem script.

Enemy Stats Include:

* Level
* CharacterHealth (Health and MaxHealth)
* CharacterLoot (Coins)
* Movement (Move Speed)

Current Augments Include:

* Scale Enemy By Level

**_Past Versions:_**

<details><summary>Version 0.1</summary>

Dynamically assigns enemy stats based on a Scriptable Object asset "Enemy Template".

To dynamically create an enemy, create a gameObject and attach the "EnemyHook" component. You can then attach EnemyHealth, EnemyLoot, and a SpriteRenderer to the object. You can optionally add EnemyHealthUI to the enemy. Create a new "Enemy Template" asset and set it up with the respective stats and fields you want. Drag and drop the new template onto your EnemyHook component and it should automatically populate the other components of the object.

--Note, this will need ongoing updates as enemy complexity increases. Introduction of any other enemy features may require a refactoring or revisiting of this code.

Author: ErikOverflow</details>

<details><summary>Version 0.2</summary>

Added movementSpeed to enemy template and EnemyHook.

Author: ErikOverflow</details>

***

### Loot Drop

<details><summary>Requirements</summary>

**Requirements**

* Enemies should have a configurable unique loot table. On death of the enemy loot should drop with a random percentage.
* Loot should convert into a functional inventory item and be added to the player's inventory upon touching it.

</details>

Character Loot is a poolable object.

_TODO: Customize loot drop rate on a per-item basis rather than the enemy as a whole._

[Loot Item](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/LootItem.cs) is a new Game Object that can be physically picked up by the player. It is placed on its own layer that does not interact with the enemies so that enemies do not get blocked or stand on top of the enemies.

**Enemy Template** was expanded to contain an array of **Item** drops. A [Character Loot](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterLoot.cs) script was added to the Enemy prefab and added to the **Enemy Hook** script.

**Character Loot** listens to the **Character Health**'s OnDeath event and triggers its _CalculateAndDropLoot()_ method on death. This method gets the loot prefab from the **Object Pool** and defines the position and **Loot Item** template.

Author: ErikOverflow