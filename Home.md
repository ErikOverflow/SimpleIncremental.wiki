# General knowledge
Prior to diving in, consider checking out one of [Unity's tutorials](https://unity3d.com/learn/tutorials).

***

## How do I read this documentation?

First you will see a list of Epics. These are the individual components of the project. Each epic is broken down into features and documented briefly with dependencies, methods, events, configurable fields, and how it interacts with other scripts. For extendable or project specific scripts there will be a brief overview of how to implement, customize, or extend them.

***

# Notable Pages

### [Scriptable Object Event System](https://github.com/ErikOverflow/SimpleIncremental/wiki/Creating-a-Scriptable-Object-Event-system)

### [Enemy Hook and Stats System](https://github.com/ErikOverflow/SimpleIncremental/wiki/Enemy-Hook-and-Enemy-Stats-System)

# Feature Epics

### [Enemy Management](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Enemy-Management)

### [Player Progression](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Player-Progression)

### [Saving and level design](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Saving-and-Level-Design)

### [Player Interaction](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Player-Interaction)

***

# Singular Responsibility!
_Most beginners make the mistake of shoving too much functionality into an individual script. While you could technically get your game working with a few giant scripts, continuing to develop and extend that code requires an impressive mental fortitude and perseverance. **If your script handles 15 different things about a player, when you need to change 1 of them you have to worry about all of them!** This is where most beginners find themselves starting a new game development project every other day as they can't possibly keep up with the complexity._

You can avoid code monoliths by coding with [SOLID design principles](https://stackify.com/solid-design-principles/) in  mind. Specifically in this case, the single responsibility principle. Every script should only be responsible for one functionality. It is at your discretion as to what degree "singular responsibility" means since technically you could have a script "responsible for the player" that does 100 different things. However, you could also technically break a script down into parts that are too small to reasonably manage as well. This is something that is learned over time, so don't sweat it. Try your best and learn from past frustrations and others.