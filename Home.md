# Space Teams PRO Wiki

<p align=justify>
The Space Teams Platform for Research and Operations (PRO), developed at the Texas A&M ASTRO Lab & SimDynamX LLC, is a platform made for large scale engineering system design, integration and collaboration. It is a Virtual Reality 'Sandbox' environment designed to enable students, government and commercial entities to collaborate, design, evaluate and experience technology, to simulate and evaluate space system architectures. Space Teams aims to enable any person or institution to contribute to humanity’s future in space. Space Teams' simulation architecture allows for quick, modular integration of physical and analytical models of the simulated environment, engineering systems, and human-computer interfaces. These components can be integrated and tested within actual operational scenarios in a richly detailed VR space. Space Teams provides the physics and environment; you provide your designs.
</p>

---

These pages will help you understand how certain aspects of Space Teams function. 

The date next to the page is the last-edited date in `YYYY/MM/DD` format.

***

### Most Recent Additions/Changes
You can see the exact content of the change by clicking the `__ revisions` link next to the title on any page, and comparing the latest iteration with an earlier copy.

01. `2025/02/12` [(Section) Use Cases](Home#use-cases)
01. `2025/02/01` [Logging & Error Handling](Logging-Error-Handling)
01. `2025/01/21` [GMRAD Planet Rendering](V&V-GMRAD-Planet-Render)
01. `2025/01/21` [The System](The-System)
01. `2025/01/21` [Importing 3D Models](Runtime-Model-Import)
01. `2025/01/02` [Entity Types](Entity-Types)
01. `2025/01/02` [The Entity / Entity Common Parameters](The-Entity)

***

- ### **Pages with** ⭐ **next to them are "required reading" to work with Space Teams.**
- **Pages with** ❌ **next to them have not yet been written.**
- **Pages with** 🚧 **next to them need additional work.**
- **Pages with** ☑️ **next to them are likely to be in a good state, at least for the time of writing.**
- **Pages with** ✅ **next to them have been recently updated (~2 months).**

# [Link to Video Tutorials](https://youtube.com/playlist?list=PLV9n3IHgy_dSeCxDTIylxtgIZdH4Ybdsu&si=RT1WyOikx9cuVDvj) ⭐

Note that almost always, the videos will be less up-to-date than the written documentation here. Also, take a look at [errata notes here](https://github.com/SimDynamX/SpaceTeamsPro/wiki/STU-Lunar-SAR-Competitor-Setup-&-Learning#-lesson-1-space-teams-setup-).

# Installing Space Teams
01.  ☑️ `2024/03/24` [System Requirements](System-Requirements)
01.  ☑️ `2024/01/30` [Installation & Setup](Installation-Setup) ⭐
01.  ☑️ `2024/01/30` [Starting your First Sim](Starting-your-First-Sim) ⭐

# The Fundamentals
**Explanation of the building blocks of a Space Teams Platform simulation.**
01.  ☑️ `2024/11/11` [How to Start a Sim](How-To-Start-a-Sim) ⭐
01.  ✅ `2024/12/26` [Space Teams Platform Simulation Structure](Sim-Structure) ⭐
01.  ✅ `2024/12/25` [The Parameter](The-Parameter) ⭐
01.  ✅ `2025/01/02` [The Entity / Entity Common Parameters](The-Entity) ⭐
01.  ✅ `2025/01/02` [Entity Types](Entity-Types) ⭐
01.  🚧 `2025/01/21` [The System](The-System) ⭐
01.  ☑️ `2024/08/03` [The Sim Config](The-Sim-Config) ⭐
01.  🚧 `2021/10/18` [The Entity Config](The-Entity-Config) ⭐

# Simulation Development Workflow
### 0. **FAQ:** Issues marked [question](https://github.com/SimDynamX/SpaceTeamsPro/issues?q=label%3Aquestion+) and [FAQ](https://github.com/SimDynamX/SpaceTeamsPro/issues?q=+label%3AFAQ+)
### General
01.  ✅ `2025/02/01` [Logging & Error Handling](Logging-Error-Handling) ⭐
01.  ❌ `2023/00/00` [Making Sim Configs](Making-Sim-Configs) ⭐
01.  🚧 `2024/03/27` [Sim Config Editor](Sim-Config-Editor) ⭐
01.  🚧 `2025/01/21` [Importing 3D Models](Runtime-Model-Import)
01.  ❌ `2025/01/03` [Catalog of Core Assets](Asset-Catalog)

### Python
01.  ☑️ `2024/11/11` [Python Developer Setup](Python-Developer-Setup)
01.  ☑️ `2024/06/18` [Make a New Python System](Make-New-Python-System)
01.  ☑️ `2024/03/25` [Python API Docs](Python-API-Docs)

### C++
01.  🚧 `2023/09/18` [C++ Developer Setup](Cpp-Developer-Setup)
01.  ❌ `2024/00/00` [C++ API Docs](Cpp-API-Docs)

### Dataset Import
01.  ❌ `2025/00/00` [GMRAD Raster Data Import](GMRAD-Raster-Import)

# Physics and Propagation
**Explanations of the methods and implementations of our physics and propagation (dynamics integration) systems.**
01.  ❌ `2025/00/00` [Propagation Types](Propagation-Types)
01.  ☑️ `2024/03/18` [Timekeeping](Timekeeping)
01.  ☑️ `2023/10/19` [ReferenceFrames](ReferenceFrames) ⭐

# Use Cases
**Explaining STP's capabilities and template projects for specific use cases.**
01.  🚧 `2025/00/00` [General Visualization](Use-Case-General-Viz)
01.  🚧 `2025/00/00` [Image Generation](Use-Case-Image-Gen)
01.  🚧 `2025/00/00` [Human-in-the-Loop Analysis and Training](Use-Case-HITL)
01.  ❌ `2025/00/00` [Vehicle Flight Dynamics Design and Analysis](Use-Case-Flight-Dynamics)
01.  ❌ `2025/00/00` [Sensor Simulation](Use-Case-Sensor-Sim)
01.  ❌ `2025/00/00` [Mission Operations Situational Awareness Digital Twin](Use-Case-Ops-Digital-Twin)
01.  ❌ `2025/00/00` [Orbit Simulation & Maneuver Planning](Use-Case-Orbital-Mechanics)
01.  ❌ `2025/00/00` [Autonomous Robotics Simulation](Use-Case-Autonomous-Robotics)
01.  ❌ `2025/00/00` [Resource Flow & Multiphysics](Use-Case-Multiphysics)
01.  ❌ `2025/00/00` [Multi-Sim-Run, Monte Carlo, Machine Learning](Use-Case-Multi-Sim-Run)
### Specific Domains
01.  ❌ `2025/00/00` [Lunar Lander Integrated Simulation](Use-Case-Lunar-Lander)
01.  ❌ `2025/00/00` [Robotic Planet Surface Operations](Use-Case-Surface-Ops)

# Verification & Validation
01. ❌ `2025/00/00` [RigidBodyPropagator](V&V-RigidBodyPropagator)
01. ✅ `2025/01/21` [GMRAD Planet Rendering](V&V-GMRAD-Planet-Render)

# Publications / Theses
**Various papers about Space Teams presented at technical conferences by ASTRO Lab & SimDynamX employees.** Ordered most to least recent.
> Note: Space Teams used to be called SpaceCRAFT.
01.  🚧 `2025/01/22` [W. Lee, A. Sein, C. Jakubik, G. Chamitoff, _Celestial and Horizon Matching Navigation Techniques for_
_Lunar Surface Operations_, AAS/AIAA Space Flight Mechanics Meeting, Kauai, Hawaii, January 19-23, 2025.](Horizon-Matching-AAS_SFM-2025)
01.  🚧 `2025/01/10` [K. Vellore, H. Cervantes, G. Gray, I. El-Loubani, I. Orrego, G. Szot, N. Wigginton, B. Wilson, G. Chamitoff, _Real-time Multi-regime Aerodynamic Modeling for Arbitrary Geometries in Planetary Atmospheric Flight_, AIAA SciTech Conference, Orlando, FL, January 6-10, 2025.]()
01.  🚧 `2025/01/10` []()
01.  🚧 `2025/01/10` []()
01.  🚧 `2025/01/10` []()
01.  🚧 `2025/01/10` []()
01.  🚧 `2025/01/10` []()
01.  🚧 `2025/01/10` []()



> WIP conversion to new format
01.  ❌ `2025/01/22` [Celestial and Horizon Matching Navigation Techniques for Lunar Surface Operations (AAS/AIAA SFM 2025)](Horizon-Matching-AAS_SFM-2025)
01.  ☑️ `2024/03/03` [Asynchronous Multiphysics for Spacecraft System Modeling and Simulation (IEEE Aero 2024)](Asynchronous-Multiphysics-IEEE-Aero-2024)
01.  ☑️ `2024/01/10` [Exploring Interaction Modalities for Hands-Free Menu Navigation: Insights from Immersive Experimentation (AIAA SciTech 2024)](Interaction-Modality-AIAA-SciTech-2024)
01.  ☑️ `2022/08/01` [Nikita Beebe Thesis - Astrogation AR Interface](Nikita-Beebe-Thesis)
01.  ❌ `2022/00/00` [SimBAD IEEE Aerospace Conference Submission](SimBAD-Conf)
01.  ❌ `2022/00/00` [William Young Thesis - SimBAD](SimBAD-Thesis)
01.  ❌ `2021/00/00` [Michael McCarthy Thesis - Prox Ops w/ Obstacle Avoidance](Michael-McCarthy-Thesis)
01.  ☑️ `2020/12/05` [Planet Rendering Paper (IEEE 2020)](Planet-Paper)
01.  ☑️ `2020/12/05` [STEM Education Through Virtual Space System Design Competitions (AIAA SciTech 2021)](STEM-Education-Through-Virtual-Space-System-Design-Competitions-AIAA-SciTech-2021)
01.  ☑️ `2020/12/01` [SpaceCRAFT Platform Paper (AIAA SciTech 2021)](Platform-Paper-AIAA-SciTech-2021)

