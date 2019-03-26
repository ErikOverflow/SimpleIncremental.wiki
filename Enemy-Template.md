[Enemy Template](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/ScriptableObjects/EnemyTemplate.cs) is a ScriptableObject that allows designers and non-coders to customize unique enemies. Templates act as a baseplate for enemy values. The values here are not necessarily going to be the same values you see in game after other scripts have modified them further.

To create a custom enemy, you can right-click anywhere in the project and select Create > Enemy Template. You can customize the following attributes:
* Name
* Sprite
* Health (Base health)
* Coins (Coins dropped on death)
* Move Speed
* Response Time (How quickly the enemy can react to changes in player direction)
* Projectile Sprite
* Ranged Damage
* Ranged Falloff Time (How long projectiles will fly before disappearing)
* Reload Time (Time between projectiles)
* Max Penetrations (Number of objects a projectile can pass through before disappearing)
* Projectile Speed
* Melee Damage (Damage that occurs to any entity that touches the enemy)
* Melee Punch Force (Knockback force on melee hit)