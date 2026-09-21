| [The Fundamentals](Home#the-fundamentals) → How To Start a Sim |
|------------------------------------|

### Up to date for Platform 0.28.0

### Related Videos:
- [Lesson 1.2: Main Menu Overview - Introduction to Space Teams PRO](https://youtu.be/pP4o9NXJlWA?si=s5I4E-m6iNjLWH4t)

Written by Connor Jakubik

---


This guide will take you through the ways that you can start a Space Teams sim. Space Teams has many varied usage methods which vary in the amount of navigating menus or scripting command line arguments required.

# 1) In the Unreal UI (`SpaceCRAFT/SpaceCRAFT.exe`)
This is the typical way users will be interacting with the application when not doing automated sim-running of some sort.

## a) Starting a Demo
01. `Demos` page from the main menu
01. Select a demo
01. `Start Demo`

## b) Starting from a custom sim config
01. `Sim` page from the main menu
01. `Singleuser` option on the top
01. Select a sim config
01. `Confirm`

## c) New Sim Wizard
01. `Design` page from the main menu
01. `New Sim Wizard` option
01. `Start Tool`
01. Now follow instructions in [Making Sim Configs](Making-Sim-Configs)

## d) Creating a Multiuser Sim
> [!NOTE]
> Multiuser sims are currently inoperative due to work in progress changes to our backend servers

## Differences for VR
Open the SpaceCRAFT app through `SpaceCRAFT_VR.bat`. From there, you are presented with the normal flat screen UI. Interact with this by pointing with your VR controller and clicking with the trigger.

You may want to log in once in flat-screen mode before starting in VR mode, in order to do the web browser login and have your credentials save.

# 2) Command line scripted start of Unreal UI
This skips the menus and starts the Unreal app directly into a simulation, with some options.
01. From the `/SpaceCRAFT` directory
01. `SpaceCRAFT.exe --sim=packages/path/to/your/sim.json`
    01. The directory can also start with `Core/packages/......` to correspond to the `Compute_Server/packages` folder in the STPro install directory, or `Local/......` to correspond to the `AppData/Local/SimDynamX/STPro/Assets` folder.

Optional arguments include:
- `-vr`: Start in VR mode (can also be done by itself to open the menu in VR)
- (temporarily removed in v0.25.0+) `-raytracing`: Run the sim with higher-fidelity raytraced shadows
- `-firstRole` bypasses Role Picker, choosing the first option in the role selection.
- `-quitOnStop` closes the application upon sim stopping externally, instead of presenting a pop-up message.

# 3) Starting the Compute_Server by itself
01. From the `/Compute_Server` directory
01. `run_Server.exe --sim=packages/path/to/your/sim.json`
    01. The directory can also start with `Core/packages/......` to correspond to the `Compute_Server/packages` folder in the STPro install directory, or `Local/......` to correspond to the `AppData/Local/SimDynamX/STPro/Assets` folder.
01. OR (v0.20.0+) `run_Server.exe -i` for Interactive Mode, then follow instructions to find the sim config you want to start

Optional arguments include:
- `-noCatchSystemExceptions`: Instead of wrapping C++ System `load()`, `init()`, `update()`, etc functions in try/catch blocks that will route exceptions to the logger, this option will leave the exceptions unhandled. Several other functions will also have their exception handling removed. If your debugger is attached to the `run_Server` process, you will be able to break-and-debug on the unhandled exceptions.
- `-det`: Run your sim using Deterministic fast-as-possible scheduling. This means your sim, which would normally run on several async threads, will run with a deterministic order and timing of events on a single thread, as fast as possible while still hitting all of the update functions. Typically, no code changes are required. Python Systems (and other clients like the SpaceCRAFT UE client) are still on separate processes and may have nondeterministic effects on the sim; we don't yet have some sort of lock-step synchronization functionality.
- `-fpexcept`: (`v0.33.0`+) Turn on Floating Point Exceptions. At the cost of some performance (typically <20% impact), all floating point calculations will be checked for bad behavior such as divide-by-zero and any operations involving NaN numbers. These exceptions show up like normal C++ exceptions.
- `-no_clear_logs`: Disable default behavior of clearing all but the 20 newest log folders.
- `--run_uuid 00000000-0000-4000-8000-000000000000`: Replace the default random run UUID with your own UUID. This UUID is used for things such as labeling log folders, so it is important that it is actually unique. This is a standard v4 UUID.

# 4) Running a sim through the Python API
- Must be running python through the Space Teams python venv for the ST version you're using. 
    - Can use `Compute_Server/sc_python.bat` to take care of this for you. 
- Use `import spaceteams as st` for importing the spaceteams python API 
    - The `spaceteams` python module is only installed in that venv, and it installs per-version when you run `FirstTimeSetup.bat`.
- Working directory must be `/Compute_Server` in the install directory.
01. `st.standalone_sim("packages/path/to/your/sim.json")`
    01. The directory can also start with `Core/packages/......` to correspond to the `Compute_Server/packages` folder in the STPro install directory, or `Local/......` to correspond to the `AppData/Local/SimDynamX/STPro/Assets` folder.
01. Use `st.stop_sim()` to end this sim, before starting another sim. 
    01. _(UNTESTED)_ Alternatively, you can wait for `st.GetSimState()` to return `st.SimState.Stopping` to wait for the sim to stop for another reason, then do `st.stop_sim()` to clean up the running sim.