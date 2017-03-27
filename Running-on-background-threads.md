# Specifying the dispatch mode
You can change the dispatch mode for the state machine by specifying a **dispatchMode** value on the @StateMachine annotation.
# Running the state machine in the calling thread
The default is for the state machine code to be executed on the thread that sends a signal. This is ok if you send a signal from a background thread or if the code in your Connections are non blocking.
> You should run the state machine on a background thread if you send a signal from a UI thread and the code in your Connections take more time than is appropriate.

**You should not use this mode if you send signals from more than one thread**. If you do so you may end up in mysterious situations where signal dispatching seems to take a lot of time for simple connections. What's happening is that the state machine is locked by another thread.
```java
@StateMachine(dispatchMode = CALLING_THREAD)
public class MyStateMachine {
```
or
```java
@StateMachine
public class MyStateMachine {
```
# Background queue
If you want the state machine to run in a separate background thread you can specify the mode BACKGROUND_QUEUE. This will create a new thread dedicated to your state machine.
> The **send()** methods will return directly if you specify a dispatch mode that runs the state machine on a background thread. That is, the signal dispatch is asynchronous. You will not be able to depend on the connection handling code to run before continuing your execution flow.

```java
@StateMachine(dispatchMode = BACKGROUND_QUEUE)
public class MyStateMachine {
```

# Shared background queue
If you do not want to create a separate thread for all state machines you can easily make them share the same background thread. You do this with the dispatch mode SHARED_BACKGROUND_QUEUE and by specifying a **queueId** value.

```java
private static final int QUEUE_ID = 2;

@StateMachine(dispatchMode = SHARED_BACKGROUND_QUEUE, queueId = QUEUE_ID)
public class FirstStateMachine { ... }

@StateMachine(dispatchMode = SHARED_BACKGROUND_QUEUE, queueId = QUEUE_ID)
public class SecondStateMachine { ... }
```
The two state machines defined above will share the same background thread.

# Specifying the thread to run connection methods on
By default the connection methods will be called by the thread in which the state machine executes. For CALLING_THREAD modes, this is the calling thread and for the other modes it is a background thread.
> If you want the connection code to run on the UI thread, which you often want when modifying view hierarchies, you can set runOnUiThread to true in your @Connection annotation.
``` java
@Connection(from = "Init", to = "LoadingContent", on = "Start",
        runOnUiThread = true)
public boolean startLoadingContent(SignalPayload payload) {
    mLoadingView.setVisibility(View.VISIBLE);
    return true;
}
```

# When are the background threads destroyed?
If you use the BACKGROUND_QUEUE mode the thread will be destroyed when there are no more hard references to the state machine or when you explicitly call **shutDown()**.

If you use the SHARED_BACKGROUND_QUEUE mode the thread will be destroyed when you have no more hard references to any of the state machines that share the thread or when you call shut down on all state machines that you have hard references to.

```java
MyStateMachineImpl machine = new MyStateMachineImpl();
machine.init(STARTING_STATE);
machine.send(A_SIGNAL); // Will execute
machine.send(ANOTHER_SIGNAL); // Might execute
machine = null;
// There are no more references to the state machine. When the garbage
// collector has time to execute it will automatically destroy the state
// machine and its corresponding background thread. Since the signal
// dispatch tasks have a reference to the state machine when they are
// running the connection methods the garbage collection will only occur
// in between signal dispatch tasks or when all signals have been handled.
```
> The garbage collector seldom has time to run between signal dispatch tasks so if you want to make sure that connections are no longer called, call **shutDown()** on the machine.

```java
MyStateMachineImpl machine = new MyStateMachineImpl();
machine.init(STARTING_STATE);
machine.send(A_SIGNAL); // Will most likely execute.
                        // It depends on if the executor has time to
                        // schedule the signal task before the shutDown
                        // call takes effect. This will be the case
                        // under normal circumstances.
machine.shutDown();
machine.send(ANOTHER_SIGNAL); // Won't execute
```

When sharing a thread:
```java
MyStateMachineOneImpl machineOne = new MyStateMachineOneImpl();
machineOne.init(MachineOne.State.STARTING_STATE);

MyStateMachineTwoImpl machineTwo = new MyStateMachineTwoImpl();
machineTwo.init(MachineTwo.State.STARTING_STATE);
machineOne.send(MachineOne.Signal.A_SIGNAL); // Will execute
machineOne = null;

// The executor and its thread will not be destroyed since we
// have a hard reference to one of the machines. However,
// the machine that we null will be garbage collected..

machineTwo.send(ANOTHER_SIGNAL); // Will execute

machineTwo = null;

// The executor and thread can now be destroyed
```

**It is still best practice to explicitly call shutDown**

Do not rely on the garbage collector. If you **do** forget to call shutDown there is a certain safe guard against reference leakage and unnecessary threads. However, you do not know exactly when the state machine will shut down, just that it will.