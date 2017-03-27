# Using the constructor
The constructors that are defined in the state machine declaration class can be used on the generated class:

```java
@StateMachine
public class MyStateMachine {

  // Skipping state and signal definitions

  private String greeting;

  public MyStateMachine(String greeting) {
    this.greeting = greeting;
  }

  @Connection(from = "STRANGERS", to="INTRODUCED", on="SAY_HELLO")
  protected boolean sayHello(SignalPayload payload) {
    System.out.println(greeting);
    return true;
  }
}
```

Now the greeting phrase can be set when creating the state chart as follows:
```java
MyStateMachineImpl stateMachine = new MyStateMachineImpl("Well hello there!");
```
**Note that we're calling the constructor on the generated class.** The generated constructor takes the exact same arguments as the constructor in the state machine declaration.

# Using a set-up signal
It is possible and sometimes preferable to pass dependencies to your state machine using a signal instead of using the constructor solution. If you do this you will be able to create the state machine as early as possible in your application lifecycle and inject the dependencies when they are properly set-up. You will thus not have a problem with delaying the instantiation of the state machine until some external event has occurred. This is exactly the type of problem that a state machine solves for you.

This is also a way to provide dependencies when they are actually needed, whether or not that is preferable is up to you.

```java
@StateMachine
public class DependencyInjectedMachine {

  public static final String KEY_RESOURCES = "resources";

  public enum States { UnInitialized, Initialized }
  public enum Signals { Init }

  private Resources resources;

  @Connection(from = "UnInitialized", to="Initialized", on="Init")
  protected boolean setUp(SignalPayload payload) {
    this.resources = payload.getObject(KEY_RESOURCES, null);
    return resources != null;
  }
}

... 
stateMachine.send(DependencyInjectedMachine.Signals.Init,
                  new SignalPayload().put(KEY_RESOURCES, resources);
)
```

The setUp Connection's Guard is only satisfied when the dependency actually exists. We do not want to go to the Initialized state without our dependencies being properly set-up. See [Recipes for error handling](https://github.com/jayway/anno-state-machine/wiki/Recipes-for-error-handling) for more information on how to handle this type of situation.