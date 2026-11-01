| [Installing Space Teams](Home#installing-space-teams) → Starting your First Sim |
|------------------------------------|

### Up to date for Platform 0.55.0

Written by Connor Jakubik

### Related Videos:
- [Lesson 1.2: Main Menu Overview - Introduction to Space Teams PRO](https://youtu.be/pP4o9NXJlWA?si=-gWlnOfxGN-zHZXo)
- [Tutorial 1.5 - Solar System Tour Demo](https://youtu.be/gkGeSkD8emM?si=GPFCweLZkQDW5PAG)
- [(Outdated) VR Menu & Solar System Explorer](https://youtu.be/KmV7PsColAs?si=e6GNTSXDhOUgyX6j)
- [Tutorial 1.5 - Solar System Tour VR Demo](https://youtu.be/CGDEgua3b7Y?si=mL8-wIK3MNt-P00H)

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Installation-Setup

---

This guide will take you through the process to start the Solar System Explorer demo, which is a good first sim to try out in Space Teams.

### Open STP SpaceCRAFT.exe
01. In Launchpad, once you have installed a version, you can click the play button icon to open Space Teams.
    
    <img width="792" alt="image" src="https://github.com/user-attachments/assets/ccf3bc7d-ac42-4279-b90d-5a55ef615fde" />

    > If you have an HDR monitor, you can click the folder icon to open the install folder then open `/SpaceCRAFT/SpaceCRAFT_HDR.bat` to launch in HDR mode for better rendering of highlights.
01. Press `F11` to toggle fullscreen.
01. Log in to your account
    01. Create new accounts on https://www.spaceteamspro.com/.
01. Click `Demos` on the left panel.
01. **The remainder of these written instructions are for Solar System Explorer. See the video(s) above to see instructions for Solar System Tour.**
    01. Currently (v0.55.0), those without a full license for Space Teams PRO cannot access Solar System Explorer.
01. Click on `Solar System Explorer`.
01. Click `Start Demo` in the bottom right.
01. Select the `Start in Earth Orbit` role, and start the sim

After some loading time, you should see the Earth from above, exactly how it should look if you were in space right now (besides the cloud coverage). The screen may be black if the sun is on the other side of the Earth. The entire solar system is explorable in this demo.

<!-- This section is replicated in the In-Sim User Interface section -->
## Controls & Tips (`UIP2D_Spectator` pawn)
- Right-click-and-drag to change view direction.
- Use `WASD`, `Space`, and `Ctrl` keys for movement, respectively forward/left/back/right, up, and down.
  - Some of these commands may not do anything for, for example, the surface walking pawn type.
  - In unconstrained-Z-axis mode (sometimes when not near a planet), use `Q` and `E` to roll the camera view.
  - Gamepad controller input also works.
- Press `Tab` to cycle between visible/hidden view modes.
- Click the `Help` button on the top bar to display controls for the spectator pawn (the entity you are inhabiting).
- Many of the UI elements have tooltips that explain more when hovered.
- The camera controls are visible by default in the top right. 
  - Click the button with the Sun icon to set proper Earth daytime exposure.
  - You can also use the scrollbar or number input.
  - Clicking the Camera button will toggle between "perfect" and "physical" camera settings
- If you leave the local area of a planet / moon, your pawn motion will be unconstrained from that planet. 
  - This means you can rotate any direction (including rolling).
  - Your velocity is now tied to solar system barycenter instead of the planet; the planet may leave you behind, especially at high timescale.
- Time control is done with `,`, `.`, and `/`.
  - These are used for what their shift-keys would do. The `,` has a `<` on it, so it slows timescale down. The `.` has a `>` on it, so it speeds timescale up.
  - `/` freezes and unfreezes the simulation (freeze sets timescale to `0.0x`, and unfreeze sets it to its most recent non-zero value).
  - If timescale is `0.0x`, pressing `,` will change timescale to `0.001x`, and pressing `.` will change timescale to `1.0x`.
  - If sim time matches real-life time within ~2 seconds of margin, `Realtime` will show in place of the timescale.
  - Pressing `RAlt`-`,` will force time to flow negative, and `RAlt`-`.` will force time to flow positive.
- More information in the [In-Sim User Interface page](In-Sim-User-Interface).


## Also try the sim in VR
1. Set up your VR headset so that it is ready to load into an application.
    - If you are using a standalone headset such as the Quest, you will need to ensure the link to your computer is active.
2. Use the glasses/goggles icon on Launchpad to open in VR mode.
3. You are presented with the normal flat screen UI on a floating window. Interact with this by pointing with your VR controller and clicking with the trigger.

You may need to log in once in flat-screen mode once before starting in VR mode. The login UI is (as of 0.27.5) partially flat screen only.

## What to Do
Post screenshots in the [Discussions section](https://github.com/SimDynamX/SpaceTeamsPro/discussions/categories/screenshots-videos) of this repository!

- If you have a gamepad connected to your computer, try using that to move around
  - Left stick for forward/back/left/right
  - Right stick for view
  - Dpad up/down to change speed
  - Left trigger to go down, right trigger to go up
  - Left/Right bumper buttons for roll left/right (when not constrained to planet)
- Find your home town
- Look at one of our Earth sites with high fidelity data:
  - Grand Canyon
  - Mt Everest
  - Hawaii
  - San Francisco
  - Big Bend
  - Kennedy Space Center
- Look at the Earth city lights at nighttime 
  - The EV button with the crescent moon icon sets proper Earth nighttime exposure
- Watch the sun set over the mountains
- Look away from bright objects and see the stars and milky way (may need to manually increase exposure)
- Find the moon in the sky, go to it
- Look at one of our Moon sites with high fidelity data:
  - South Pole
  - Apollo 15 & 17 landing sites
- Go to the other planets
  - The outer planets will require lowering EV to see them; they're far from the sun!
- Mars points of interest:
  - Gale Crater (Curiosity)
  - Jezero Crater (Perseverance & Ingenuity)
  - Valles Marineris
  - Olympus Mons
- Continue reading pages in this wiki and make your own sims!