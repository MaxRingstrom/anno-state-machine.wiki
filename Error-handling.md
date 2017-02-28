There are a few patterns that are extremely useful when dealing with error type signals.
#Catching unhandled errors - The general error handler
```java
@Connection ( from = "*", to = "UnhandledError", on = "Error" )
```

By creating a **global transition** that listens for the *Error* signal you have a general error handler that will be called when no local transition connections exist that handle the error.

#Handling some errors differently
```java
@Connection ( from = "GettingData", to = "NotFoundError", on = "Error" )
public boolean onNotFound(SignalPayload payload) {
  boolean guardIsSatisfied = 404 == payload.getInt(ERROR_CODE, -1);
  if (guardIsSatisfied) {
    // Handle 404 error
  }
  return guardIsSatisfied;
}

@Connection ( from = "*", to = "GenericError", on = "Error" )
public boolean onUnhandledError(SignalPayload payload) {
  // Handle generic error
  return true;
}

...

machine.send(Error, new SignalPayload().putInt("ERROR_CODE", 404));
```

If a 404 error is received when *Getting data* the local signal transition's guard will be satisfied and a specific 404 error handling will be triggered. If any other error is received, the generic error handling will be triggered.
