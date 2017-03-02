This page will introduce scenarios in which Anno State Machine can be used.

# Track user flow
If you write an application in which you wish to observe certain usage patterns it is quite easy to implement using a state machine.

Create global state machine that can receive signals for common user actions, such as when going to a certain page or doing a certain action on a page. Send all signals to the state machine and write linked states for the behavior that you wish to observe. Then write a Global any signal transition that resets the state machine to the initial state if the user does an action that is not part of the behavior flow.

