Connections listen to signals and react to them.

##Explicit connections##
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