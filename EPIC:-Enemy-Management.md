# Features

### Spawning enemies (In progress by Raganvald)

Documentation MIA

### Enemy Attacks (Open)

Documenation MIA

### Enemy Scaling

Documentation MIA

***

### Enemy Movement

**Version 0.1**

Movement.cs is a Monobehaviour with inspector configurable **target** and **terminationDistance**. Any GameObject with a Movement script attached can be triggered to start movement by calling movementComponent.StartMovement(). The enemy will continue to move until it reaches the terminationDistance from its target. It will then invoke the OnMovementFinished event.

--Outstanding Bug: Prefabs cannot target a transform. I (Erik) was wrong on making this configurable. Will need to find and set target to chase during runtime (during Awake or OnEnable).

--Should not require ongoing updates as other code changes. This has no upward or sibling dependencies.

--Possible optimizations: Move logic to a Coroutine. This removes the Update method for each enemy which can have significant overhead, and will not consume any CPU cycles when not moving.

--Possible future iterations: Use rigidbody2D and colliders with a velocity to automatically stop movement upon collision with player.

Author: Voley

***

### Dynamic Enemies

**Version 1.0**

All enemy logic is now controlled by an EnemyStatsSystem, an EnemyHook, and a series of StatAugments. The EnemyStatsSystem contains a reference to the EnemyHook all StatAugment components (ordered by priority) attached to the enemy. 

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

### Loot Drop (Assigned to Teseract)

Documentation MIA