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

Every cycle (in this example, the Update() cycle) the state machine performs all actions and transitions for the current state. This removes the need to check all complex logic every cycle, and instead allows the system to focus only on the current state's logic. For example, if a game only allows a character to jump when they are touching the ground, then there is no need to perform any jump logic when they are already airborn. In a finite state machine, the airborn state would not include the "Jump" action.

# Why use an a Finite State Machine?

A state machine acts as a manager of your more granular components and can be a very useful tool in organizing/maintaining them. However, improper usage of a Finite State Machine can directly contradict singular responsibility and slog future development. Occasionally, the finite state machine removes some of the conditional logic responsibility from child scripts, which can impact their re-usability. The decision between putting extra logic in the finite state machine versus in the scripts is is controlling can be a tricky one, and ultimately there is no right answer. A rule of thumb I like to follow is: _If a script can't function without the state machine, then the logic needs to be re-balanced._ This doesn't mean that the script has to work immediately without the state machine, but it does mean that the script should be easily adapted/triggered without one. A state machine should only act as a macro-manager of the game state.