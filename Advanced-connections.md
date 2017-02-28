There are two types of connections; transitions and spies.

**Transitions** are connections that move the state machine from one state to another.

**Spies** are connections that react to signals but do not move the state machine to another state.
Local signal transition and Global signal transition Connections are described in [Basic connections](https://github.com/jayway/anno-statechart/wiki/Basic-connections). They are, as their names indicate, transition type Connections. Now we'll describe the remaining transition type Connections and all the Spy type Connections.

## Local any signal transition
Reacts to all signals in a specific state and moves the state machine from one state to another.
```java
@Connection( from = "Start",
             to = "Unhandled",
             signal = "*")
public boolean onUnhandledSignalInStart(SignalPayload payload) {
  System.out.println("A signal was not handled by a Local signal transition in Start")
  return true;
}
```
## Global any signal transition
Reacts to all signals in a all states that have not been handled by another transition connections and moves the state machine from the current state to another.
```java
@Connection( from = "Start",
             to = "Unhandled",
             signal = "*")
public boolean onUnhandledSignalInStart(SignalPayload payload) {
  System.out.println("A signal was not handled by a Local signal transition in Start")
  return true;
}
```

##Local signal spy
A **Local signal spy** reacts to a specific signal in a specific state without it leading to a state transition. You create a local specific signal spy by setting a wildcard "*" as the **to state**.
```java
@Connection( from = "*",
             to = "*",
             signal = "Error")
public boolean onUnhandledErrorSomewhere(SignalPayload payload) {
  System.out.println("An error occurred");
  return true;
}
```
## Global signal spy
A **Global signal spy** listens to a specific signal in all states and will not result in a state transition. It is declared by using a wildcard as both the from and to state.
```java
@Connection( from = "*",
             to = "*",
             signal = "ButtonClicked")
public boolean onSpiedOnButtonClick(SignalPayload payload) {
  System.out.println("A button was clicked!")
  return true;
}
```
The example above would be able to spy on all button clicks regardless of state.

## Local any signal spy
## Global any signal spy

See [Connection-priority-order](https://github.com/jayway/anno-statechart/wiki/Connection-priority-order) for the full list of Connections and their respective priority of execution.