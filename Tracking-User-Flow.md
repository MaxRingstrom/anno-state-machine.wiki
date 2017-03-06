If you write an application in which you wish to observe certain usage patterns it is quite easy to implement using a state machine.

Create global state machine that can receive signals for common user actions, such as when going to a certain page or doing a certain action on a page. Send all signals to the state machine and write linked states for the behavior that you wish to observe. Then write an any signal or inverse signal transition that resets the state machine to the initial state if the user does an action that is not part of the behavior flow.

## Track when the user likes something and then unlikes it directly after
You want to know when a user "regrets" liking something directly after they liked something. This can be used for when people accidentally like something while scrolling on a mobile phone. There are some interesting aspects here that can be hard to keep track of if not visualizing the states. For simplicity's sake this machine will only receive two user action signals, *Liked* and *Unliked*.

![](https://github.com/jayway/anno-state-machine/blob/master/doc/diagrams/LikeUnlikeExample.png)

There's an idle state that is returned to as soon as the flow we look for is aborted. This state listens for the first signal in the flow that we are interested in and ignores all other signals.

We keep track of the last liked item in the state machine and use that for the guard in the *Unlike* connections. If the item that was just liked is un-liked we move to a waiting state. We do not want to report "regrets" if the user is toggling like/un-like over and over again.

We do report the event if the user likes or unlikes something else **or enough time has passed**. When moving to the *WaitingForNextAction* state we start a timer that sends a *Timeout* signal after a while. The *Timeout*, *Like* or *Unlike* signals trigger a report of the event unless the same item is liked again within the wait period.


