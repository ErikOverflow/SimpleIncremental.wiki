# General knowledge
Prior to diving in, consider checking out one of [Unity's tutorials](https://unity3d.com/learn/tutorials).

## How do I read this documentation?
For each milestone or feature created, a commit will be created that encompasses the changes and labeled below. The commits and documentation will be in order, but if you are particularly interested in a feature, you can click on a link in the index below.

# Milestone guide

[Milestone 1 - Basic Damage and Healing functionality](https://github.com/ErikOverflow/SimpleIncremental/wiki/Basic-Damage-and-Healing)

[Milestone 2 - Adding Functionality to the Health Bar using Delegates/Events](https://github.com/ErikOverflow/SimpleIncremental/wiki/Adding-Functionality-to-the-Health-Bar-using-Delegates-Events)

[Milestone 3 - Creating a Scriptable Object Event System](https://github.com/ErikOverflow/SimpleIncremental/wiki/Creating-a-Scriptable-Object-Event-system)

[Milestone 4 - Extending Scriptable Object Event system to pass a GameObject](https://github.com/ErikOverflow/SimpleIncremental/wiki/Extending-Scriptable-Event-system-to-pass-parameters)

[Milestone 5 - Creating an extendable Abstract class and using Coroutines](https://github.com/ErikOverflow/SimpleIncremental/wiki/Create-an-extendable-Abstract-class-and-use-Coroutines)

# Singular Responsibility!
_Most beginners make the mistake of shoving too much functionality into an individual script. While you could technically get your game working with a few giant scripts, continuing to develop and extend that code requires an impressive mental fortitude and perseverance. **If your script handles 15 different things about a player, when you need to change 1 of them you have to worry about all of them!** This is where most beginners find themselves starting a new game development project every other day as they can't possibly keep up with the complexity._

You can avoid code monoliths by coding with [SOLID design principles](https://stackify.com/solid-design-principles/) in  mind. Specifically in this case, the single responsibility principle. Every script should only be responsible for one functionality. It is at your discretion as to what degree "singular responsibility" means since technically you could have a script "responsible for the player" that does 100 different things. However, you could also technically break a script down into parts that are too small to reasonably manage as well. This is something that is learned over time, so don't sweat it. Try your best and learn from past frustrations and others.

# Epics

### [Enemy Management](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Enemy-Management) (curently focusing only on this epic)

### [Player Progression](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Player-Progression)

### [Saving and level design](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Saving-and-Level-Design)

### [Player Interaction](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Player-Interaction)