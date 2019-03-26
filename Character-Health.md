[Character Health](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs) has 3 custom methods:

* .ResetHealth() _(Sets health equal to maxHealth)_
* .TakeDamage(int amount) _(removes amount from health)_
* .Heal(int amount) _(adds amount to health)_

The script also has 2 events that are invoked whenever the logical conditions are met:
* HealthChanged _(invoked at the end of all 3 methods)_
* OnDeath _(invoked from TakeDamage when health goes below 0)_

These events allow other components to subscribe and listen for triggers. The important thing to note is that CharacterHealth is agnostic of the listeners to these events and will function the same with as few or as many listeners as someone can configure.