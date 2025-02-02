| [Simulation Development Workflow](Home#simulation-development-workflow) → Logging & Error Handling |
|------------------------------------|

### Up to date for Platform 0.28.0

Written by Connor Jakubik

---

# Logging

On the Compute_Server or any Python System, console output as well as logging to a file are all handled by our custom-made _Atomic Logger_ feature. This is a threadsafe logging framework that has configurable console and file outputs, does colored text output with ANSI escape sequences, and allows many separately-configured Logger objects to write to overlapping sets of output files / pipes with proper mutual-exclusion locking.

_On-Screen Log Messages_ and _On-Screen Alerts_ are typically broadcast across an entire sim, and show up in both the Compute_Server / Python System console / logs as well as on-screen on connected SpaceCRAFT clients.

In the SpaceCRAFT Unreal Engine client, _Fatal_ errors are typically handled by popping up a modal window with the error message and asking if the user wants to quit or return to the menu. Non-Fatal errors are typically indicated in the on-screen log message console. SpaceCRAFT.exe (the Unreal Engine client program) doesn't have logging-to-file enabled in the User Release at this time (v0.28.0); that only happens in development builds.

## Log Severities
- `Info`/`INFO`: Normal information output.
- `Warning`/`WARN`: Something happened that is unusual and could indicate a problem.
- `Error`/`ERROR`: There is a problem that requires attention, and the sim accuracy could be compromised as a result.
- `Fatal`/`FATAL`: There is a problem that the sim cannot recover from, and the sim should close immediately.

# Error Handling

## C++ System / Compute_Server
When an unhandled exception or other internal error occurs in a C++ System, unless the `-noCatchSystemExceptions` argument is passed directly to the `run_Server` executable, the exception is caught and printed by the Fatal log function. As of 0.28.0, operating system level crashes such as a Read Access Violation (segfault) are not handled as exceptions, and instead immediately terminate the program. Attaching a debugger program such as Visual Studio to the `run_Server.exe` process before starting a sim can help to diagnose this issue.
> We are testing a change to allow handling these crashes as typical exceptions.

## Python System
When an unhandled exception or other internal error happens in a Python System, the `custom_exception_handler` that is set up at the top of the Python System reroutes and prints the traceback and exception text to that Python System's log file. Additionally, the "normal" output of the Python System (`print()`) is rerouted to buffers in the main Compute_Server process (`run_Server`). In the event of a presumed crash on one of the Python Systems, this buffer is printed to the main log file. There are some edge cases where a Python System may exit immediately without logging, usually due to a complex error in async Python code created by the user.

# How to use the Logger
C++:
```c++
// In a System:
logger.Info("My message");
logger.Fatal("Something bad happened, more details should be provided for debugging"); 
// This routes to both the main simulation log file and the System Instance specific log file.

// From a place where no logger exists yet
AtomicLogger::Logger logger;
// TODO example on setting logger options
logger.Info("My message"); // Same usage from here
```

Python:
```python
# In a System:
st.logger_Info("My message")
st.logger_fatal("Something bad happened, more details should be provided for debugging")
# This routes to only the PySys log file for this system.
```

# How to use OnScreen functions
- OnScreenAlert: Send alert that is shown on all app screens, is deduplicated by topic name, and is erased after a few seconds. The deduplication works by the alert changing to show the freshest message per topic in the alert view.
- OnScreenLogMessage: Send message that is shown on all app screens, and stays in a log.

C++:
```c++
// During a sim:
SimGlobals::OnScreenLogMessage("My message", "TheCategory", st_global::Severity::Info);
SimGlobals::OnScreenLogMessage("Something bad happened", "TheCategory", st_global::Severity::Error);
SimGlobals::OnScreenAlert("My message", "TheTopic", st_global::Severity::Info);
SimGlobals::OnScreenAlert("Something bad happened", "TheTopic", st_global::Severity::Error);
// All OnScreen messages/alerts cause a log message to be saved on all programs which receive it.
```

Python:
```python
# During a sim:
st.OnScreenLogMessage("My message", "TheCategory", st.Severity.Info)
st.OnScreenLogMessage("Something bad happened", "TheCategory", st.Severity.Error)
st.OnScreenAlert("My message", "TheTopic", st.Severity.Info)
st.OnScreenAlert("Something bad happened", "TheTopic", st.Severity.Error)
```

# Log output directories
Sort by most-recently-modified while browsing these folders.
- `Compute_Server/Logs/*.log`
- `Compute_Server/Logs/*_PySys_*.log`
- `Compute_Server/Logs/Systems/`

When a new log file is created that matches the name of an old log file, we move the old copy to the same filepath with `-BACKUP-.log` instead of `.log`.

# Log Severities
- `Info` - Standard message
- `Warning` - Something concerning has happened
- `Error` - Something is not functioning correctly and should be resolved but this does not end the simulation
- `Fatal` - Something has gone wrong and the sim is being terminated because to continue would be undefined behavior
- `Chat` - Special use severity indicating this is for a chat message