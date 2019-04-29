# What is a Finite State Machine?

Think of an FSM (Finite State Machine) like a **big if statement** structure. "If this, then do that." "If this other thing, then do something else." It contains a finite list of states that each perform their own logic.

Each **State** contains:
* **Actions**
    * Unique logic performed while in the state.
* **Transitions**
    * How this state _transitions_ to other states.

Each **Transition** contains:
* **Decision**
    * Conditional statement.
* **True State**
    * State to transition to if the **Decision** is true.
* **False State**
    * State to transition to if the **Decision** is false.

Every cycle (in this example, the Update() cycle) the state machine performs all actions and transitions for the current state. If a transition decides to change states, then the current state migrates to the new state immediately.

# Why use an a Finite State Machine?

A state machine acts as a manager of your more granular components and can be a very useful tool in organizing/maintaining them. However, improper usage of a Finite State Machine can directly contradict singular responsibility and slog future development.