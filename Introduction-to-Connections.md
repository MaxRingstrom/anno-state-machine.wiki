[Connection types](#explicit-connection)

[Connection type priorities](#Connection-type-priorities)
#Connection types
##Explicit connection##
An **Explicit Connection** is the most commonly used connection. It listens for a signal in one state and moves the state machine to another state if its **Guard** is satisfied. The Connection method takes a *SignalPayload* as argument which is sent along with the signal.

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
##Eavesdropping Connection
An **Eavesdropping connection** reacts to signals in a state without it leading to a state transition. You create an eavesdropping connection by setting a wildcard "*" as the **to state**.
```java
@Connection( from = "RetrievingContent",
             to = "*",
             signal = "ContentLoaded")
public boolean onEavesdropContentLoaded(SignalPayload payload) {
  System.out.println("Eavesdropped that content has loaded!")
  return true;
}
```

## Global Eavesdropper
A Global eavesdropper listens to a signal regardless of the current state and will not result in a state transition. It is declared by using a wildcard as both the from and to state.
```java
@Connection( from = "*",
             to = "*",
             signal = "ButtonClicked")
public boolean onEavesdropOnButtonClicks(SignalPayload payload) {
  System.out.println("A button was clicked!")
  return true;
}
```
The example above would be able to eavesdrop on all button clicks regardless of state.
## Global connection
A Global connection works in the same way as an Explicit connection but listens for a specific signal in all states. If the signal is sent but it isn't explicitly handled by an Explicit connection it will be intercepted by this Global connection.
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
1. Eavesdroppers - *All will run*
2. Global eavesdroppers - *All will run*
3. Explicit connections - *One or more will run depending on guards*
4. Global connections - *One or more will run if no explicit connection's guard was* **satisfied**

The order of execution of the Connections within one group is defined by the order of their declaration in the state machine declaration class.

![](https://github.com/jayway/anno-statechart/blob/master/doc/diagrams/ConnectionTypePriority.png)