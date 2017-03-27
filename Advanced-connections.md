There are two types of connections; transitions and spies.

**Transitions** are connections that move the state machine from one state to another.

**Spies** are connections that react to signals but do not move the state machine to another state.
Local and global signal transitions are described in [Basic connections](https://github.com/jayway/anno-statechart/wiki/Basic-connections). They are, as their names indicate, transition type connections. Now we'll describe the remaining transition type connections and all the Spy type connections.

## Local any signal transition
Reacts to all signals in a specific state and moves the state machine from one state to another.
```java
@Connection( from = "Start",
             to = "Unhandled",
             on = "*")
public boolean onUnhandledSignalInStart(SignalPayload payload) {
  System.out.println("A signal was not handled by a Local signal transition in Start")
  return true;
}
```
## Global any signal transition
Reacts to all signals in all states that have not been handled by another transition connections and moves the state machine from the current state to another. It is declared by using a wildcard for "from" and "on".
```java
@Connection( from = "*",
             to = "Unhandled",
             on = "*")
public boolean onUnhandledSignal(SignalPayload payload) {
  System.out.println("The signal " + payload.getSignal() + " was not handled by a local or global signal transition.");
  return true;
}
```

## Local signal spy
A **Local signal spy** reacts to a specific signal in a specific state without it leading to a state transition. You create a local specific signal spy by specifying a wildcard "*" as "to".
```java
@Connection( from = "RetrievingData",
             to = "*",
             on = "Error")
public boolean onErrorWhenRetrievingData(SignalPayload payload) {
  System.out.println("An error occurred");
  return true;
}
```
## Global signal spy
A **Global signal spy** listens to a specific signal in all states and will not result in a state transition. It is declared by using a wildcard as both the from and to state.
```java
@Connection( from = "*",
             to = "*",
             on = "ButtonClicked")
public boolean onSpiedOnButtonClick(SignalPayload payload) {
  System.out.println("A button was clicked!")
  return true;
}
```
The example above would be able to spy on all button clicks regardless of state.

## Local any signal spy
A **Local any signal spy** listens to all signals in one specific state and will not result in a state transition. It is declared by using a wildcard for both "to" and "on".
```java
@Connection( from = "PlayingMovie",
             to = "*",
             on = "*")
public boolean onUserInteracting(SignalPayload payload) {
  System.out.println("The user is interacting with the screen, keep the screen bright!")
  return true;
}
```
## Global any signal spy
A **Global any signal spy** listens to all signals in all states and will not result in a state transition. It is declared by wildcards for all three values.
```java
@Connection( from = "*",
             to = "*",
             on = "*")
public boolean onSignal(SignalPayload payload) {
  System.out.println("Incoming signal: " + payload.getSignal())
  return true;
}
```
See [Connection-priority-order](https://github.com/jayway/anno-statechart/wiki/Connection-priority-order) for the full list of Connections and their respective priority of execution.