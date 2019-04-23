##### Dependencies (What do I need to include to use this script in another projec?):

* None

##### Public Methods:

* _LevelUp()_ - Instantly Levels up the player.
* _GainExperience(int amount)_ - Gains _amount_ experience and will trigger LevelUp when needed.

##### Public Events:

* _OnLevelUp_ - Triggers when a player's level increases.
* _OnExperienceGained_ - Triggers when the player gains experience.

##### Configurable Fields:

* None

##### General Overview:

This requires external scripts to invoke LevelUp and GainExperience. This can be from a button, enemy deaths, etc.