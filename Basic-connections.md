There are two basic connections that can be used to create surprisingly versatile state machines. There are six more types of connections that are explained further in [Advanced connections](https://github.com/jayway/anno-statechart/wiki/Advanced-connections). However, the two connection types described below are sufficient for a wide range of use cases.

##Local signal transition
A **Local signal transition** is the most commonly used Connection. It listens for a specific signal in a specific state and moves, or **transitions**, the state machine to another state if its **Guard** is satisfied. The Connection method takes a *SignalPayload* as argument which is sent along with the signal.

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
The Guard allows for multiple Connections listening to the same signal but to react differently depending on the signal's **payload**.

> The return value in the Connection method states whether or not the Connection's **Guard** is **satisfied**. The Guard is **satisfied** if the return value is true or **unsatisfied** if it is false.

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
The example above will make the onErrorNotFound connection's guard satisfied if the error code is 404, and onInternalServerError if the error code is 500. Note that the signal **Error** is used by both connections.

## Global signal transition
A **Global signal transition** works in the same way as a Local specific signal transition but listens for a specific signal in **all** states. If the signal is sent but it isn't handled by a Local transition it will be intercepted by this Global specific signal transition.
```java
@Connection( from = "*",
             to = "Error",
             signal = "Error")
public boolean onUnhandledError(SignalPayload payload) {
  System.out.println("An error has occurred!")
  return true;
}
```
If you combine the example in the Guard section that listens for 404 and 500 errors with the above example you get a specific handling of 404 and 500 errors **and** a global error handling for all other errors.
# Which Connection will be called first?

> Local Connections are called before global Connections. This is true for transition type Connections, which both of the described Connections are.

> The order of execution of the Connections within one group is defined by the order of their declaration in the state machine declaration class.

There are other types of Connections that you can read about in [Advanced Connections](https://github.com/jayway/anno-statechart/wiki/Advanced-connections). The priority of execution for all types of Connections is described in [Connection priority order](https://github.com/jayway/anno-statechart/wiki/Connection-priority-order).
