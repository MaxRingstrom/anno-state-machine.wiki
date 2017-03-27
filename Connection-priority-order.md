* Connection types that are **Local** will be called before their **Global** counterparts.
* Connections that react to specific signals are always called before those reacting to all signals.
* If a signal is caught by a **transition type** connection and its guard is satisfied then no other **transitions** following it in the priority chain will be called.
* Spies are __**always**__ called. This is different from transition type connections. No spy at any level will block another spy from receiving a signal.

## Priority list
1. Local signal spies - Always called
2. Local any signal spies - Always called
3. Local signal transitions - Always called
4. Local any signal transitions - Called if no guards in 3 are satisfied.
5. Global signal spies - Always called
6. Global any signal spies - Always called
7. Global signal transitions - Called if no guards in 3 or 4 are satisfied
8. Global any signal transitions - Called if no guards in 3, 4 or 7 are satisfied.
9. OnExit
10. OnEnter
11. Auto connections

The order of execution of the Connections within one group is defined by the order of their declaration in the state machine declaration class.
