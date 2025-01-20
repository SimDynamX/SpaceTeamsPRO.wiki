| [Simulation Development Workflow](Home#simulation-development-workflow) → Logging & Error Handling |
|------------------------------------|

### Up to date for Platform 0.28.0

Written by Connor Jakubik

---

# Logging & Error Handling

On the Compute_Server or any Python System, console output as well as logging to a file are all handled by our custom-made _Atomic Logger_ feature. This is a threadsafe logging framework that has configurable console and file outputs, does colored text output with ANSI escape sequences, and allows many separately-configured Logger objects to write to overlapping sets of output files / pipes with proper mutual-exclusion locking.

When an unhandled exception or other internal error occurs in either a C++ System or a Python System, unless a particular option is changed, the exception is caught and printed by the Fatal log function.

On-Screen Log Messages and On-Screen Alerts are typically broadcast across an entire sim, and show up in both the Compute_Server / Python System console / logs as well as on-screen on connected SpaceCRAFT clients.

In the SpaceCRAFT Unreal Engine client, fatal errors are typically handled by popping up a modal window with the error message and asking if the user wants to quit or return to the menu. Non-fatal errors are typically indicated in the on-screen log message console. SpaceCRAFT.exe doesn't have logging-to-file enabled in the User Release at this time (v0.28.0); that only happens in development builds.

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
- OnScreenAlert: Send alert that is shown on all app screens, is deduplicated by topic name, and is erased after a few seconds.
- OnScreenLogMessage: Send message that is shown on all app screens, and stays in a log.

C++:
```c++
// During a sim:
SimGlobals::OnScreenLogMessage("My message", "TheCategory", st_global::Severity::Info);
SimGlobals::OnScreenLogMessage("Something bad happened, more details should be provided for debugging", "TheCategory", st_global::Severity::Error);
SimGlobals::OnScreenAlert("My message", "TheTopic", st_global::Severity::Info);
SimGlobals::OnScreenAlert("Something bad happened, more details should be provided for debugging", "TheTopic", st_global::Severity::Error);
// All OnScreen messages/alerts cause a log message to be saved on all programs which receive it.
```

Python:
```python
# During a sim:
st.OnScreenLogMessage("My message", "TheCategory", st.Severity.Info)
st.OnScreenLogMessage("Something bad happened, more details should be provided for debugging", "TheCategory", st.Severity.Error)
st.OnScreenAlert("My message", "TheTopic", st.Severity.Info)
st.OnScreenAlert("Something bad happened, more details should be provided for debugging", "TheTopic", st.Severity.Error)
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