[Connection types](#connection-types)

[Connection type priority](#connection-type-priority)
#Connection types
##Local specific signal transition##
A **Local specific signal transition** is the most commonly used connection. It listens for a specific signal in a specific state and moves the state machine to another state if its **Guard** is satisfied. The Connection method takes a *SignalPayload* as argument which is sent along with the signal.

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
##Local specific signal spy
A **Local specific signal spy** reacts to a specific signal in a specific state without it leading to a state transition. You create a local specific signal spy by setting a wildcard "*" as the **to state**.
```java
@Connection( from = "RetrievingContent",
             to = "*",
             signal = "ContentLoaded")
public boolean onSpiedContentLoaded(SignalPayload payload) {
  System.out.println("Spied that content has loaded!")
  return true;
}
```

## Global specific signal spy
A **Global specific signal spy** listens to a specific signal in all states and will not result in a state transition. It is declared by using a wildcard as both the from and to state.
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
## Global specific signal transition
A **Global specific signal transition** works in the same way as a Local specific signal transition but listens for a specific signal in all states. If the signal is sent but it isn't explicitly handled by a Local specific signal transition or Local any signal transition it will be intercepted by this Global specific signal transition.
```java
@Connection( from = "*",
             to = "Error",
             signal = "Error")
public boolean onUnhandledError(SignalPayload payload) {
  System.out.println("An error has occurred!")
  return true;
}
```

# Connection type priority
1. Local specific signal spies - Always called
2. Local any signal spies - Always called
3. Local specific signal transitions - Always called
4. Local any signal transitions - Called if no guards in 3 are satisfied.
5. Global specific signal spies - Always called
6. Global any signal spies - Always called
7. Global specific signal transitions - Called if no guards in 3 or 4 are satisfied
8. Global any signal transitions - Called if no guards in 3, 4 or 7 are satisfied.

The order of execution of the Connections within one group is defined by the order of their declaration in the state machine declaration class.

![](https://github.com/jayway/anno-statechart/blob/master/doc/diagrams/ConnectionTypePriority.png)