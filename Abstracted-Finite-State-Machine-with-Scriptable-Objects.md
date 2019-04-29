# What is a Finite State Machine?

Think of an FSM (Finite State Machine) like a **big if statement** structure. "If this, then do that." "If this other thing, then do something else." It contains a finite list of states that each perform their own logic.

Each state contains:
* **Actions**
    * Unique logic performed while in the state.
* **Transitions**
    * How does the system move between states

# Why use an a Finite State Machine?

A state machine acts as a manager of your more granular components and can be a very useful tool in organizing/maintaining them. However, improper usage of a Finite State Machine can directly contradict singular responsibility and slog future development.