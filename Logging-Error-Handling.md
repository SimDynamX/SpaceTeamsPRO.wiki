| [Simulation Development Workflow](Home#simulation-development-workflow) → Logging & Error Handling |
|------------------------------------|

### Up to date for Platform 0.27.5

Written by Connor Jakubik

---

# Logging & Error Handling

On the Compute_Server or any Python System, console output as well as logging to a file are all handled by our custom-made _Atomic Logger_ feature. This is a threadsafe logging framework that has configurable console and file outputs, does colored text output with ANSI escape sequences, and allows many separately-configured Logger objects to write to overlapping sets of output files / pipes with proper mutual-exclusion locking.

When an unhandled exception or other internal error occurs in either a C++ System or a Python System, unless a particular option is changed, the exception is caught and printed by the Fatal log function.

On-Screen Log Messages and On-Screen Alerts are typically broadcast across an entire sim, and show up in both the Compute_Server / Python System console / logs as well as on-screen on connected SpaceCRAFT clients.

In the SpaceCRAFT Unreal Engine client, fatal errors are typically handled by popping up a modal window with the error message and asking if the user wants to quit or return to the menu. Non-fatal errors are typically indicated in the on-screen log message console. SpaceCRAFT doesn't have logging-to-file enabled in the User Release at this time (v0.27.5); that only happens in development builds.

# Log output directories
Sort by most-recently-modified while browsing these folders.
- `Compute_Server/Logs/*.log`
- `Compute_Server/Logs/*_PySys_*.log`
- `Compute_Server/Logs/Systems/`
> WIP

# Log Severities
- `Info` - Standard message
- `Warning` - Something concerning has happened
- `Error` - 
> WIP