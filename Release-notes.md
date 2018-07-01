# Version 1.2.2
* Allowing for multiple signals in connection. Separate signals with comma.
# Version 1.2.1
* Automatically fetching payload data with the type and name of parameters in connection methods.
# Version 1.2.0
* Reporting throwables in StateMachineEventListener
# Version 1.1.3
* Fixed issue where an unreachable return statement was generated when using guardless auto connections
# Version 1.1.2
* Improved error handling when generating state machine implementation classes. Instead of failing the generation of the state machine which results in a lot of compile errors we now show warnings for invalid state machine declarations and fail after the machines have been compiled. 
# Version 1.1.1
* Fixed bug where SignalPayload argument was not recognised if it had a generic type specified.
# Version 1.1.0
* SignalPayload is now optional in connection methods
* Guards on connections are now optional (set boolean return on connections for guard, otherwise void)
* Coloring guarded connections red in json model exporter

**Warning - A bug has been found in production. This version breaks machines in which the SignalPayload argument is of type SignalPayload\<Signal\>. This will be fixed ASAP.**
# Version 1.0.2
* Fixed issue #15 - An auto transition with runOnMainThread=true that was triggered from the init state lead to a main thread deadlock.
# Version 1.0.1
* Created a separate library (anno-state-machine-processor) for the annotation processor code
# Version 1.0.0
* Fixed issue where OnEnter and OnExit runOnUiThread didn't work
# Version 0.0.6
* Fixed issue where auto transitions weren't shown in model description unless the same state had local signal transitions.
# Version 0.0.5
* Added auto transitions to model description in generated class and in json model output
# Version 0.0.4
* It is now possible to add Strings and Objects to the SignalPayload that is sent with a signal.
* The Android lib now uses a Logcat implementation for state machine logging instead of the standard SystemOutLogger.
# Version 0.0.3
* Introduced auto transitions