# State machine
A state machine has a set of distinct states. One state is active at a time and the active state changes depending on the signals that are received.

![](https://github.com/jayway/anno-statechart/blob/master/doc/diagrams/StateMachineIntroduction.png)

The wonderful thing about state machines is that you declare and visualise the logical flow of your code. You have clearly defined states that your code moves through and you can easily see which events lead to which results. You no longer have to rely on sets of flags or complex decision flows to keep track of what your program should do in different situations.
# Signal
A signal represents an event or a request that may or may not be of interest for a specific state.
# Signal payload
A signal **may** carry a payload of data with it.
# Connection
A Connection states that it is interested in reacting to a signal. There are many types of Connections but the most commonly used one listens for a specific signal in a specific state and moves the state machine to another state when the signal is received. A Connection runs a piece of code when it is activated. That is, **code is run when a state transition occurs**.
# Guard
A Connection has a Guard which states whether or not the state machine should transition to the next state. The Guard checks the signal's payload or other circumstances to see if its requirements are met. This allows for handling a signal differently depending on its payload or other circumstances. An example is when an error signal may contain an error code and you may want to go to different error states depending on the error code.

![](https://github.com/jayway/anno-statechart/blob/master/doc/diagrams/GuardsIntroduction.png)