# General knowledge
Prior to diving in, consider checking out one of [Unity's tutorials](https://unity3d.com/learn/tutorials).

***

## How do I read this documentation?
Each feature or component of this code will be documented with dependencies, dependents, and a brief overview of how to implement, customize, or extend them. I personally find line by line code breakdowns to be overkill, but I'll try to call out important Unity or C# concepts that are used so that you can learn from them. 

First you will see a list of Epics. These are the individual components of the project. Each epic is broken down into features and documented briefly with dependencies, methods, and events, as well as how it interacts with other scripts.

Below is a Code Hierarchy that highlights how scripts affect one another. _Note: this is not the same as a GameObject hierarchy._ Most scripts are independently functional. That being said, many scripts "affect" other scripts in one way or another. This hierarchy shows what each script current affects and the script functionality will be detailed more thoroughly on individual pages.

***

# Epics

### [Enemy Management](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Enemy-Management)

### [Player Progression](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Player-Progression)

### [Saving and level design](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Saving-and-Level-Design)

### [Player Interaction](https://github.com/ErikOverflow/SimpleIncremental/wiki/EPIC:-Player-Interaction)

***

# Code Documentation and Hierarchy

### Enemy Hierarchy

* Character Level

* [Enemy Template](https://github.com/ErikOverflow/SimpleIncremental/wiki/Enemy-Template)
    * [Enemy Hook & Enemy Stats System](https://github.com/ErikOverflow/SimpleIncremental/wiki/Enemy-Hook-and-Enemy-Stats-System)
        * Sprite Renderer
        * [Character Health](https://github.com/ErikOverflow/SimpleIncremental/wiki/Character-Health)
        * Character Loot
        * Enemy Movement
        * Enemy Attack Ranged
        * Enemy Attack Melee
        * All Stat Augments on the GameObject or its children

* [Character Health](https://github.com/ErikOverflow/SimpleIncremental/wiki/Character-Health)
    * Character Health UI
    * Character Health Effect
* [Enemy Targeting](https://github.com/ErikOverflow/SimpleIncremental/wiki/Enemy-Targeting)
    * Enemy Movement
    * Enemy Attack Ranged
* [Scale Enemy By Level](https://github.com/ErikOverflow/SimpleIncremental/wiki/Scale-By-Enemy-Level) (Stat Augment) 
    * Character Health
    * Character Loot
    * Enemy Attack Ranged
    * Enemy Attack Melee

***

# Singular Responsibility!
_Most beginners make the mistake of shoving too much functionality into an individual script. While you could technically get your game working with a few giant scripts, continuing to develop and extend that code requires an impressive mental fortitude and perseverance. **If your script handles 15 different things about a player, when you need to change 1 of them you have to worry about all of them!** This is where most beginners find themselves starting a new game development project every other day as they can't possibly keep up with the complexity._

You can avoid code monoliths by coding with [SOLID design principles](https://stackify.com/solid-design-principles/) in  mind. Specifically in this case, the single responsibility principle. Every script should only be responsible for one functionality. It is at your discretion as to what degree "singular responsibility" means since technically you could have a script "responsible for the player" that does 100 different things. However, you could also technically break a script down into parts that are too small to reasonably manage as well. This is something that is learned over time, so don't sweat it. Try your best and learn from past frustrations and others.