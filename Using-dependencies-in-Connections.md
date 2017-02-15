#Using dependencies in Connections
The constructors that are defined in the state machine declaration class can be used on the generated class:

```java
@StateMachine
public class MyStateMachine {

  // Skipping state and signal definitions

  private String greeting;

  public MyStateMachine(String greeting) {
    this.greeting = greeting;
  }

  @Connection(from = "STRANGERS", to="INTRODUCED", signal="SAY_HELLO")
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