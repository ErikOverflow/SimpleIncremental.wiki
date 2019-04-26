### Script: [CharacterHealthUI.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs)

***

##### Dependencies:

* [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealth.cs)

##### Public Methods:

* None

##### Public Events:

* None

##### Configurable Fields:

* healthBar - **Transform** of the **GameObject** that will be shrunken or increases in size in respect to % health remaining.

##### General Overview:

Listens to CharacterHealth component's _HealthChanged_ event and changes the scale.x of the healthBar transform to reflect percentage health.