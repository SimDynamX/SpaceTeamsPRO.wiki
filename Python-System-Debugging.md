| [Simulation Development Workflow](Home#simulation-development-workflow) → Python System Debugging |
|------------------------------------|

### Up to date for Platform 0.44.2

Written by Connor Jakubik

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Installation-Setup
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Python-Developer-Setup
> - https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Cpp-Developer-Setup

---

# Python System Debugging

As a first resort, log messages and other forms of output should be used to inspect your code. There are however some programming issues that require a real IDE-based debugger to sort out. In normal programming, the IDE can be started in debugging mode and the code immediately stops at breakpoints and freezes execution on demand. Space Teams Python Systems are run as separate processes, which means there is a special procedure necessary to enter a debugging session where you can examine both the Python code and C++ objects behind it.

## Extra per-install/per-update setup steps for Python debugger

01. Complete the [C++ Developer Setup](Cpp-Developer-Setup), as we will be using some tools from there.
01. Navigate to `<Install directory>/Compute_Server/externals`
01. Double click `py-install-x64-windows.exe`

    <img width="617" height="415" alt="Screenshot 2026-02-13 170241" src="https://github.com/user-attachments/assets/bc9325d1-bced-41bb-abf0-48c9e0670e10" />
01. Double click `py-install-x64-windows.exe`

    <img width="658" height="402" alt="image" src="https://github.com/user-attachments/assets/395b2001-9853-4edd-8d70-fc8c470c5016" />
01. `Modify`

    <img width="696" height="448" alt="Screenshot 2026-02-13 170352" src="https://github.com/user-attachments/assets/8120bb4c-ace8-4b74-b947-8eb50882287c" />
01. No changes needed on this screen; `Next`

    <img width="678" height="423" alt="Screenshot 2026-02-13 170358" src="https://github.com/user-attachments/assets/12f36d72-a43a-4de1-bd3f-c334ec66d619" />
01. Check `Download debugging symbols` and `Download debug binaries`.
01. `Install`

## Setting up a simulation to be debugged

Python Systems are loaded and connected before the `Lobby` sim state is active. The `Lobby` sim state is the best time to attach a debugger to a Python System, as the Python interpreter can be waiting inside `st.connect_to_sim()` indefinitely during this state. This is also before the `st.BeforeInit(function)` and `st.BeforeRuntime(function)` functions has been run.

As of v0.44.2, the only ways to have the simulation not automatically continue from `Lobby` state are:
01. Run the simulation from the Unreal Client and wait before clicking `Start Simulation` in the role selection window.
01. Do your own sleep/waiting logic inside C++ or Python code.

## Attaching to a Python System in the Visual Studio debugger

> NOTE: Not VS Code; that would be a different process.

### Once you have the simulation running (in `Lobby` state or later, such as `Sync`/`Init`/`Runtime`):

01. Open Visual Studio to the `<install dir>/Compute_Server` folder as is explained in the C++ Developer Setup.
01. Open the `Debug` tab at the top of the window.
    
    <img width="391" height="584" alt="Screenshot 2026-02-13 174121" src="https://github.com/user-attachments/assets/7faaff13-4eea-41e1-b801-e0da239a61a1" />
01. Select `Attach to Process...`

    <img width="1123" height="624" alt="Screenshot 2026-02-13 174107" src="https://github.com/user-attachments/assets/cd9262c2-3222-4b1d-8be0-d9ee0e9511bc" />
01. Filter processes shown by typing `python.exe` in the top left field.
01. There will be two processes for each Python System. You will probably need to expand the rightmost `Command Line` section of this window in order to see the name of the Python System.
01. When you find the Python System you want to attach to, Select the version that has `Type` of `Python, x64`.
01. For Python code debugging, ensure the `Code Type` is set to both `Native` and `Python (native) code`.
    > WIP this may be slightly wrong; try `Python (native) code` and `Python` instead if you see issues.
    01. Mostly for core developers, but also if you have a reason to examine the C++ objects, instead maybe pick `Native` only.
01. `Attach`

Now your debugger is attached to this Python System. Here are some ways to start debugging:
- Find your python file with `File`->`Open`->`File...`, then add a breakpoint.
- Press the pause button, change the active `Thread` to `Main Thread`, and examine the Call Stack. Sometimes, this may be outside of your viewable code.

# Extra Tips
01. In Visual Studio, you can have a debugger attached to as many processes as you wish. This means you can have breakpoints in C++ and a number of Python Systems simultaneously.