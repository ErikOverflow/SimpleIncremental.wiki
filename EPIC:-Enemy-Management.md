# Features

### Spawning enemies (In progress by Raganvald)

Documentation in the works

***


### Enemy Attacks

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

***

### Enemy On-Hit effects

**Version 1.0**

A script CharacterHealthEffect subscribes to the CharacterHealth.HealthChanged event and plays a particle system when health changes.

Depends directly on CharacterHealth and a ParticleSystem being attached and configured to the GameObject.

Author: Raganvald

***

### Enemy Scaling by Level

**Version 1.0**

A Scale By Enemy Level script was created and added as a StatAugment to be picked up by the EnemyStatsSystem described in the Dynamic Enemies section below.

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

Author: ErikOverflow

***

### Enemy Movement

<details><summary>Requirements</summary>

* Enemies should stand still when there are no targets. If there is a current target, the enemy should begin moving and continue moving at a configurable move speed.

* Enemies should not have immediate response times. They should have a configurable delay in changing their movement direction.

</details>

Dependencies:

* Enemy Targeting
    * On New Target Acquired
    * On Target Lost

Methods:

* Stop Chasing
* Start Chasing
* Chase Target

Configurable Fields:

* Move Speed
* Response Time

[Enemy Movement](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyMovement.cs) reads its target from **Enemy Targeting**. **Enemy Movement** also subscribes to **Enemy Targeting**'s _OnNewTargetAcquired_ and _OnTargetLost_ events to trigger _Start Chasing_ and _Stop Chasing_.

_ChaseTarget()_ is a coroutine that runs every _Response Time_seconds and redirects the enemy towards its target.

<details><summary>Past Versions</summary>
**Version 0.1**

Movement.cs is a Monobehaviour with inspector configurable **target** and **terminationDistance**. Any GameObject with a Movement script attached can be triggered to start movement by calling movementComponent.StartMovement(). The enemy will continue to move until it reaches the terminationDistance from its target. It will then invoke the OnMovementFinished event.

**--Outstanding Bug: Prefabs cannot target a transform unless they are placed in a scene. Cannot spawn enemies with a target. I (Erik) was wrong on making this configurable. Will need to find and set target to chase during runtime (during Awake, Start, or OnEnable).**

--Should not require ongoing updates as other code changes. This has no upward or sibling dependencies.

--Possible future iterations: Use rigidbody2D and colliders with a velocity to automatically stop movement upon collision with player.

Author: Voley

</details>

***

### Dynamic Enemies

**Version 1.0**

All enemy initialization logic is now controlled by an EnemyStatsSystem, an EnemyHook, and a series of StatAugments. The EnemyStatsSystem contains a reference to the EnemyHook all StatAugment components (ordered by priority) attached to the enemy. 

Enemy Templates contain a Sprite, Name, and any "base data" for the Enemy's stats.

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