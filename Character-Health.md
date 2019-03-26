[Character Health](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs) has 3 custom methods:

* .ResetHealth()
* .TakeDamage()
* .Heal()

The entire script is pretty small, so I won't be explaining the mathematics or logic for these methods here.

The script also has 2 events that are invoked whenever the logical conditions are met:
* HealthChanged (invoked at the end of all 3 methods)
* OnDeath (invoked from TakeDamage when health goes below 0)

These events allow other components to subscribe and listen for triggers. The important thing to note is that CharacterHealth is agnostic of the listeners to these events and will function the same with as few or as many listeners as someone can configure.