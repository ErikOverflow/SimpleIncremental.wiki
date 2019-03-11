# Features

### Spawning enemies

Documentation MIA

### Enemy Attacks

Documentation MIA

### Enemy Scaling

Documentation MIA

### Enemy Movement

Documentation MIA

### Dynamic Enemies

**Version 0.1**

Dynamically assigns enemy stats based on a Scriptable Object asset "Enemy Template".

To dynamically create an enemy, create a gameObject and attach the "EnemyHook" component. You can then attach EnemyHealth, EnemyLoot, and a SpriteRenderer to the object. You can optionally add EnemyHealthUI to the enemy. Create a new "Enemy Template" asset and set it up with the respective stats and fields you want. Drag and drop the new template onto your EnemyHook component and it should automatically populate the other components of the object.

--Note, this will need ongoing updates as enemy complexity increases. Introduction of any other enemy features may require a refactoring or revisiting of this code.

### Loot Drop

Documentation MIA