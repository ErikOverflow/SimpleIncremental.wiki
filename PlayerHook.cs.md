##### Dependencies:

* [PlayerTemplate](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/ScriptableObjects/PlayerTemplate.cs)
* [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs)
* [PlayerWeaponHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerWeaponHook.cs)

##### PublicMethods:

* _Hook()_ - Initializes the player component's base values.

##### Public Events:

* None

##### Configurable Fields:

* **playerTemplate** - Scriptable object that defines the base values for the gameObject's components.

##### General Overview:

This script gets components attached to the gameObject and sets their base values based on a template.

##### Example:

I have 2 classes to select for my character: A Mage or a Paladin. These are playerTemplate scriptable objects.

If I pick Mage, my base health will be lower than if I had picked Paladin. The PlayerHook initializes the base health (and default weapon) values based on the template selected.