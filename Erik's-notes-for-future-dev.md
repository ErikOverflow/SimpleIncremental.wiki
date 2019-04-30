Bullet point items are complete

* **_https://github.com/ErikOverflow/SimpleIncremental/blob/37928c1b8e3d719792afb28abbe99e58d3a6e7de/Simple%20Incremental/Assets/Scripts/Monobehaviours/UIInventorySlot.cs#L13_**

* **_- Remove the null check and instead call item?.Clicked()_**
* **_- Change .Clicked() to .Use()_**

* **_UIInventoryPanel.cs can cause a performance bottleneck is too many items are picked up all at once (each triggering the UI to be updated). To fix this:_**

* **_- Implement a "Dirty" flag to update the UI the next time is opened, rather than immediately upon item pickup._**

* **_EnemyAttackMelee.cs had this marked on it: //ToDo - Change tag functionality to selectable option in inspector rather than a hardcoded string. Alternatively, modify phsyics matrix to only allow interaction with player layer._**

* **_- ^ Look into this_**

* **_Refactor SpawnPoint.cs a bit to make field and method names more generic, as well as set some methods to protected instead of public._**

* **_Look into using Mathf.clamp on CharacterHealth to clamp health between 0 and maxHealth, rather than an if statement._**

* **_Change CharacterHealthUI to use a slider instead of transform._**

Remove LevelUp() method from CharacterLevel. PlayerLevel is now used for the player, so this should be a strict data class. (perhaps eliminate characterLevel altogether)

Modify CharacterLoot to have an item specific droprate, and not a character specific droprate.

Add another method to the ObjectPooler that returns a generic component type, rather than just GameObject by default.

Remove CompareTag from the EnemyAttackMelee. Tags are not intuitive. Just get the CharacterHealth component, and handle interactivity between entities using the physics matrix.

Remove EnemyAttackRanged dependency on animator.

Revisit EnemyHook's null checks. SpriteRenderer should not be optional. Rendering character visuals will likely be handled by an animator.