| [The Fundamentals](Home#the-fundamentals) → The System |
|------------------------------------|

### Up to date for Platform 0.17.0.

Written by Connor Jakubik.

---

# C++ Systems

To write simulation behavior in C++, a user duplicates our template System subclass through a tool to establish all the boilerplate code, then writes code inside the `load()`, `init()`, `update()` and other System member functions that will be called by the Compute_Server in a thread specific to that System during the simulation. The Space Teams Platform is distributed publicly with certain C++ core code header files available, which allows users to integrate their System code directly with the server for maximum performance. Systems are subclasses of the core [System class](../blob/master/Compute_Server/server/System.h). Before running the simulation, Systems are compiled into dynamically linked libraries, then used to create System Instances according to what is specified in a Sim Config file.

For a particular `Source` DLL, there can be several System Instances declared in a Sim Config, with different `Inst_Parameters`, `Frequency`, assignment to entities, etc. Each System Instance gets its own thread, where the Compute_Server attempts to call its update functions at the specified frequency, or as close to that as possible.

# Taskflows

`Taskflow` Systems are declared in the `Taskflows` section of the Sim Config. `TaskflowTask` System Instances, instead of operating in their own thread, operate as part of the Taskflow executor, which runs the tasks in a concurrent environment while satisfying dependencies on the run-order of certain tasks. This is how you can enforce strict ordering between Systems if required. Typically, it will be possible to avoid bad behavior such as race conditions even without resorting to a Taskflow by designing your System code well and using Events where appropriate.

## Sim Config Example
> Work in progress

# Python Systems

For writing simulation behavior in Python instead of C++, Space Teams includes a Python API library. This library encapsulates most of the functionality of the Compute_Server. The Python scripts that use it are 100% "normal" Python, as opposed to "embedded" python scripting where you can't install pip packages. We include a Python executable of a particular version (accessible in windows as .\sc_python.bat) alongside our application because we don't make prebuilt Python API versions for more than that one version. Python System scripts are spun off from the Compute_Server with special configuration options in order to connect to the running sim. The `sc.connect_to_sim(sys.argv)` function is where the Python API starts a local copy of the simulation and connects.

Python Systems have their `.py` file specified as `Source` instead of their DLL, and they do not use the `Frequency` parameter. Python systems are free to set up their own loop, use the loop of a UI library, just run through some scripts without a loop, or whatever the programmer desires. Exit the sim without stopping it by `sc.leave_sim()`, or stop the sim with `sc.stop_sim()`.

The Python API is as close as possible to the C++ API syntax. Instead of templates on param functions to identify the variable type of the param value, the first argument is `sc.VarType.something`.

## Code Examples
Take a look at how we make `packages/TestingTools/ParamWrangler.py`.
> Work in progress

# Order of Ops Guarantees

**During a simulation, this is a timeline of events relevant to Systems in the Compute_Server:**
- `SimState::Loading`
- C++ Systems are constructed by loading from DLLs.
- Python System processes are started but will hang on `sc.connect_to_sim()` until `SimState::Runtime` happens.
- All Systems' `load()` functions get run.
- `SimState::Lobby`
- `SimState::Runtime`
- All C++ Systems get put onto their own threads (special handling for Taskflows/TaskflowTasks).
- **All subsequent bullet points can happen with no dependencies on order between System Instances (besides Taskflow specific stuff).**
- All C++ Systems start `init()` in parallel at somewhat random time offset from each other.
- `initPerEntity()` for each System.
- `update()` then `updatePerEntity()` for each System, in a loop, with time calculations to try to maintain the given frequencies.
- `SimState::Stopping`
- Wait for an update/updatePerEntity loop to complete for each System.
- `end()` for each System.
- After all Systems `end()`, simulation program is allowed to terminate.

If the program is terminated by other means such as a `Ctrl-C` in the terminal or through Task Manager, the program terminates immediately without finishing init/update stuff or calling the `end()` function.

# Events

Space Teams has an Event feature to fill the gap of modeling individual events such as a button being pushed instead of constantly-updating effects such as gravity. An Event Listener can be added with an ID it's listening for from anywhere in the program, and Events that were dispatched from anywhere in the sim with that ID execute a lambda function "delegate" that was supplied when adding the Listener. Events are dispatched with a ParamMap "payload", which is supplied to any delegates it executes.

## Code Examples
> Work in progress