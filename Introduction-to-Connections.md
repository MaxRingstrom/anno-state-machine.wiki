[Transitions](#transitions)

[Spies](#spies)

[Connection type priority](#connection-type-priority)

There are two types of connections; transitions and spies.
#Transitions
Transitions are connections that move the state machine from one state to another.

##Local signal transition
A **Local signal transition** is the most commonly used connection. It listens for a specific signal in a specific state and moves the state machine to another state if its **Guard** is satisfied. The Connection method takes a *SignalPayload* as argument which is sent along with the signal.

This connection transitions from "nameOfStateToListenIn" to "stateToMoveTo" when the "signalToListenFor" is intercepted.

```java
@Connection( from = "nameOfStateToListenIn",
             to = "stateToMoveTo"
             signal = "signalToListenFor")
public boolean someName(SignalPayload payload) {
  return true;
}
```

###Guard
The Guard allows for multiple Connections listening to the same signal but to react differently depending on the signal's **payload** (or other circumstances).

The return value in the Connection method states whether or not the Connection's **Guard** is **satisfied**. The Guard is **satisfied** if the return value is true or **unsatisfied** if it is false.

An example:

```java
@Connection( from = "RetrievingContent",
             to = "ErrorNotFound",
             signal = "Error")
public boolean onErrorNotFound(SignalPayload payload) {
  return 404 == payload.getInt("ERROR_CODE", -1);
}

@Connection( from = "RetrievingContent",
             to = "ErrorInternalServerError",
             signal = "Error")
public boolean onInternalServerError(SignalPayload payload) {
  return 500 == payload.getInt("ERROR_CODE", -1);
}
```
## Global signal transition
A **Global signal transition** works in the same way as a Local specific signal transition but listens for a specific signal in all states. If the signal is sent but it isn't explicitly handled by a Local specific signal transition or Local any signal transition it will be intercepted by this Global specific signal transition.
```java
@Connection( from = "*",
             to = "Error",
             signal = "Error")
public boolean onUnhandledError(SignalPayload payload) {
  System.out.println("An error has occurred!")
  return true;
}
```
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
#Spies
Spies are connections that react to signals but do not move the state machine to another state.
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

# Connection type priority

* Connection types that are **Local** will be called before their **Global** counterparts.
* Connections that react to specific signals are always called before those reacting to all signals.
* If a signal is caught by a **transition type** connection and its guard is satisfied then no other **transitions** following it in the priority chain will be called.
* Spies are __**always**__ called. This is different from transition type connections. No spy at any level will block another spy from receiving a signal.

##Priority list
1. Local signal spies - Always called
2. Local any signal spies - Always called
3. Local signal transitions - Always called
4. Local any signal transitions - Called if no guards in 3 are satisfied.
5. Global signal spies - Always called
6. Global any signal spies - Always called
7. Global signal transitions - Called if no guards in 3 or 4 are satisfied
8. Global any signal transitions - Called if no guards in 3, 4 or 7 are satisfied.

The order of execution of the Connections within one group is defined by the order of their declaration in the state machine declaration class.
