_Created for University of Sydney; specific to their use case._

Written by Connor Jakubik

# Per-User Setup
01. Make an account on https://console.spacecraft-vr.com/

# Setup of any newly downloaded Space Teams version
01. [Installation & Setup](Installation-Setup)

# e360 Startup
01. Do the normal NOVA VR startup instructions
01. Set mode to `QUAT` in NOVA Manager
01. `Start NOVA`
01. Ensure Mixed Reality Portal is working properly
01. (Pending setup changes) ~~Check OpenXR Motion Compensation~~
01. Open the `SpaceTeamsPro_x.x.x_e360` folder on the Desktop
01. Every 24 hours, the user needs to reauthenticate:
    01. Open `SpaceCRAFT/SpaceCRAFT.exe`
    01. Sign in with your https://console.spacecraft-vr.com/ account.
    01. Exit once you see the main menu.
01. To start the VR sim, open `SpaceCRAFT/e360_LunarLander.bat`
    01. (I might have not yet renamed this from `e360_sim.bat`)

# e360-specific scripts and files
- `Compute_Server/packages/Motion_e360/e360_Rotation.py`
    - Takes relative state of lander and applies it to the NOVA motion base over a socket connection
- `Compute_Server/packages/Motion_e360/sims/LL_Sim_e360.json`
    - Sim Config containing sim initial conditions and definitions for System Instances, including the `e360` Python System which uses the above path `Motion_e360/e360_Rotation.py` as its `Source`