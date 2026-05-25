# Space Teams PRO Wiki

<p align=justify>
Space Teams PRO, developed at the Texas A&M ASTRO Lab & SimDynamX LLC, is a platform made for large scale engineering system design, integration and collaboration. It is a Virtual Reality 'Sandbox' environment designed to enable students, government and commercial entities to collaborate, design, evaluate and experience technology, to simulate and evaluate space system architectures. Space Teams aims to enable any person or institution to contribute to humanity’s future in space. Space Teams' simulation architecture allows for quick, modular integration of physical and analytical models of the simulated environment, engineering systems, and human-computer interfaces. These components can be integrated and tested within actual operational scenarios in a richly detailed VR space. Space Teams provides the physics and environment; you provide your designs.
</p>

---

These pages will help you understand how certain aspects of Space Teams function. 

The date next to the page is the last-edited date in `YYYY/MM/DD` format.

***

### Most Recent Additions/Changes
You can see the exact content of the change by clicking the `__ revisions` link next to the title on any page, and comparing the latest iteration with an earlier copy.
01. `2026/05/25` [C++ Developer Setup](Cpp-Developer-Setup)
01. `2026/03/26` [Curve Drawing](Curve-Drawing)
01. `2026/03/26` [Primitives](Primitives)
01. `2026/02/13` [Python System Debugging](Python-System-Debugging)
01. `2026/02/13` [Logging & Error Handling](Logging-Error-Handling)
01. `2026/02/02` [Python API Docs](Python-API-Docs)

***

- ### **Pages with** ⭐ **next to them are "required reading" to work with Space Teams.**
- **Pages with** ❌ **next to them have not yet been written.**
- **Pages with** 🚧 **next to them need additional work.**
- **Pages with** ☑️ **next to them are likely to be in a good state, at least for the time of writing.**
- **Pages with** ✅ **next to them have been recently updated (~2 months).**

# Video Tutorials

At this time, most of the video tutorials are too out of date to be the first documentation you see on a topic. Please continue to the written documentation, and maybe come back and see the videos later.

~~Note that almost always, the videos will be less up-to-date than the written documentation here. Also, take a look at [errata notes here](https://github.com/SimDynamX/SpaceTeamsPro/wiki/STU-Lunar-SAR-Competitor-Setup-&-Learning#-lesson-1-space-teams-setup-).~~

### ~~[Link to Video Tutorials](https://youtube.com/playlist?list=PLV9n3IHgy_dSeCxDTIylxtgIZdH4Ybdsu&si=RT1WyOikx9cuVDvj)~~

# Installing Space Teams
01.  ✅ `2025/10/14` [System Requirements](System-Requirements)
01.  ☑️ `2024/01/30` [Installation & Setup](Installation-Setup) ⭐
01.  ☑️ `2025/07/19` [Starting your First Sim](Starting-your-First-Sim) ⭐

# The Fundamentals
**Explanation of the building blocks of a Space Teams Platform simulation.**
01.  ☑️ `2024/11/11` [How to Start a Sim](How-To-Start-a-Sim) ⭐
01.  ✅ `2025/12/11` [Space Teams Platform Simulation Structure](Sim-Structure) ⭐
01.  ☑️ `2024/12/25` [The Parameter](The-Parameter) ⭐
01.  ☑️ `2025/08/19` [The Entity / Entity Common Parameters](The-Entity) ⭐
01.  ✅ `2025/11/20` [Entity Types](Entity-Types) ⭐
01.  ✅ `2025/12/12` [The System](The-System) ⭐
01.  ☑️ `2024/08/03` [The Sim Config](The-Sim-Config) ⭐
01.  🚧 `2021/10/18` [The Entity Config](The-Entity-Config) ⭐
01.  🚧 `2025/12/11` [Simulation Design](Sim-Design)

# Simulation Development Workflow
### 0. **FAQ:** Issues marked [question](https://github.com/SimDynamX/SpaceTeamsPro/issues?q=label%3Aquestion+) and [FAQ](https://github.com/SimDynamX/SpaceTeamsPro/issues?q=+label%3AFAQ+)
### Setup
01.  ✅ `2025/10/06` [Local Asset Git Repos](Asset-Git-Repos) ⭐

### General
01.  ✅ `2026/02/13` [Logging & Error Handling](Logging-Error-Handling) ⭐
01.  ❌ `2023/00/00` [Making Sim Configs](Making-Sim-Configs) ⭐
01.  🚧 `2024/03/27` [Sim Config Editor](Sim-Config-Editor) ⭐
01.  ☑️ `2025/08/01` [Importing 3D Models](Runtime-Model-Import)
01.  ❌ `2025/01/03` [Catalog of Core Assets](Asset-Catalog)

### Python
01.  ☑️ `2024/11/11` [Python Developer Setup](Python-Developer-Setup)
01.  ☑️ `2024/06/18` [Make a New Python System](Make-New-Python-System)
01.  ✅ `2026/02/02` [Python API Docs](Python-API-Docs)
01.  ✅ `2026/02/13` [Python System Debugging](Python-System-Debugging)

### C++
01.  ✅ `2026/05/25` [C++ Developer Setup](Cpp-Developer-Setup)
01.  ❌ `2024/00/00` [C++ API Docs](Cpp-API-Docs)

### Dataset APIs
01.  ❌ `2025/00/00` [GMRAD Raster Data Sampling](GMRAD-Raster-Sampling)

# Physics and Propagation
**Explanations of the methods and implementations of our physics and propagation (dynamics integration) systems.**
01.  ✅ `2025/12/08` [Entity Propagation](Entity-Propagation) ⭐
01.  🚧 `2024/03/18` [Timekeeping](Timekeeping)
01.  ☑️ `2023/10/19` [ReferenceFrames](ReferenceFrames) ⭐

# Visualization
**Information and explanation on various visualizers present to users of Space Teams PRO's graphical client.**
01.  ✅ `2026/03/26` [Curve Drawing](Curve-Drawing)
01.  ✅ `2026/03/26` [Primitives](Primitives)

# Use Cases
**Explaining STP's capabilities and template projects for specific use cases.**
01.  🚧 `2025/02/14` [General Visualization](Use-Case-General-Viz)
01.  🚧 `2025/02/14` [Image Generation](Use-Case-Image-Gen)
01.  🚧 `2025/02/14` [Human-in-the-Loop Analysis and Training](Use-Case-HITL)
01.  🚧 `2025/03/28` [Vehicle Flight Dynamics Design and Analysis](Use-Case-Flight-Dynamics)
01.  🚧 `2025/03/28` [Sensor Simulation](Use-Case-Sensor-Sim)
01.  🚧 `2025/03/28` [Mission Operations Situational Awareness Digital Twin](Use-Case-Ops-Digital-Twin)
01.  ❌ `2025/00/00` [Orbit Simulation & Maneuver Planning](Use-Case-Orbital-Mechanics)
01.  ❌ `2025/00/00` [Autonomous Robotics Simulation](Use-Case-Autonomous-Robotics)
01.  ❌ `2025/00/00` [Resource Flow & Multiphysics](Use-Case-Multiphysics)
01.  ❌ `2025/00/00` [Multi-Sim-Run, Monte Carlo, Dataset Creation](Use-Case-Multi-Sim-Run)

### Specific Domains
01.  ❌ `2025/00/00` [Lunar Lander Integrated Simulation](Use-Case-Lunar-Lander)
01.  ❌ `2025/00/00` [Robotic Planet Surface Operations](Use-Case-Surface-Ops)

# Verification & Validation
**Documentation and links to publications which explain the accuracy of our modeling and our methods for verification/validation.**
01. ❌ `2025/00/00` [Rigid-Body Propagation](V&V-Rigid-Body-Propagation)
01. ❌ `2025/00/00` [High Fidelity Gravity Anomaly](V&V-Gravity-Anomaly)
01. ✅ `2025/10/10` [GMRAD Planet Rendering](V&V-GMRAD-Planet-Render)

# Publications / Theses
**Various papers that describe or use Space Teams presented at technical conferences by ASTRO Lab & SimDynamX employees.** Ordered most to least recent. Up to date as of `2025/02/01`.
> Note: Space Teams used to be called SpaceCRAFT.
01.  🚧 `2025/01/22` (Lunar Surface Navigation) W. Lee, A. Sein, C. Jakubik, G. Chamitoff, _**Celestial and Horizon Matching Navigation Techniques for Lunar Surface Operations**_, AAS/AIAA Space Flight Mechanics Meeting, Kauai, Hawaii, January 19-23, 2025. [(Access)](Horizon-Matching-AAS_SFM-2025)
01.  ☑️ `2025/01/10` (Aerodynamic Modeling) K. Vellore, H. Cervantes, G. Gray, I. El-Loubani, I. Orrego, G. Szot, N. Wigginton, B. Wilson, G. Chamitoff, _**Real-time Multi-regime Aerodynamic Modeling for Arbitrary Geometries in Planetary Atmospheric Flight**_, AIAA SciTech Conference, Orlando, FL, January 6-10, 2025. [(Access)](Aerodynamic-Modeling-AIAA-SciTech-2025)
01.  ☑️ `2025/01/10` (Space Vehicle Design) A. Lanham, I. Short, M. Boyle, M. Bradberry, J. Elegores, K. Elmore, N. Maupin, M. Miller, N. Siodlarz, W. Truoy, W. Lee, A. Sein, G. Chamitoff, **_The Planetary Exploration Transport_**, AIAA SciTech Conference, Orlando, FL, January 6-10, 2025. [(Access)](PET-AIAA-SciTech-2025)
01.  🚧 `2024/04/26` (Space Vehicle Design) M. Boyle, M. Bradberry, K. Correa, D. Dunlop, J. Elegores, K. Elmore, M. King, A. Lanham, C. Lubin, M. Maupin, M. Miller, N. Siodlarz, I. Short, W. Truoy, G. Chamitoff, **_Planetary Exploration Transport (PET)_**, Poster, Texas A&M Engineering Showcase, College Station, TX, April 26, 2024. [(Access)](PET-TAMU-Engr-Showcase-2024)
01.  🚧 `2024/04/02` (Relativistic Effects Simulation) A. Sein, W. Lee, C. Jakubik, N. McHenry, O. Mohmand, N. Vanous, G. Chamitoff, **_Relativistic Virtual-Reality Space Mission Simulator_**, Poster, NAE Space and Time Symposium, Texas A&M University, College Station, TX, April 2, 2024. [(Access)](Relativistic-Simulation-NAE-Spacetime-2024)
01.  ☑️ `2024/03/09` (Multiphysics Simulation) C. Jakubik, L. Floyd, G. Chamitoff, **_Asynchronous Multiphysics for Spacecraft System Modeling and Simulation, IEEE Aerospace Conference_**, Big Sky, Montana, MT, March 2-9, 2024. [(Access)](Asynchronous-Multiphysics-IEEE-Aero-2024)
01.  ☑️ `2024/03/09` (Relativistic Localization) A.Sein, W. Lee, C. Jakubik, N. McHenry, O. Mohmand, N. Vanous, G. Chamitoff, **_Relativistic Localization for Solar System Navigation_**, IEEE Aerospace Conference, Big Sky, Montana, MT, March 2-9, 2024. [(Access)](Relativistic-Localization-IEEE-Aero-2024)
01.  ☑️ `2024/01/12` (VR UI) I.Gomez, S. DeNicola, N. McHenry, G. Chamitoff, A. McNamara, **_Exploring Interaction Modalities for Hands-Free Menu Navigation: Insights from Immersive Experimentation_**, AIAA SciTech Forum and Exposition, Orlando, FL, Jan 8-12, 2024. [(Access)](Interaction-Modality-AIAA-SciTech-2024)
01.  ☑️ `2022/10/11` (VR-Enhanced Exercise) N. Keller, R. Whittle, N. McHenry, A. Johnson, C. Duncan, L. Ploutz-Snyder, G. de la Torre, M. Sheffield-Moore, G. Chamitoff, A. Diaz-Artiles, **_Virtual Reality “exergames”: A promising countermeasure to improve motivation and restorative effects during long duration spaceflight missions_**, Frontiers in Physiology: Environmental, Aviation and Space Physiology, 11 October 2022. [(Access)](VEEP-Physiology-2022)
01.  🚧 `2023/10/01` (Surface Ops Simulation) W. Lee, G. Dalton, A. Sein, C. Jakubik, C. Duncan, N. McHenry, T. Weidner, G. Chamitoff, **_Integrated Lunar Surface EVA and Telerobotic Operations Simulation for Crew Training_**, NASA Space Grant Western Conference, Houston, Texas, October 2022. [(Access)](Surface-Ops-Space-Grant-Western-2022)
01.  🚧 `2022/09/01` (Surface Ops Simulation) W. Lee, G. Dalton, A. Sein, C. Jakubik, C. Duncan, N. McHenry, T. Weidner, G. Chamitoff, **_Virtual Reality Multiuser Simulation of Surface Operations for Artemis and Mars missions_**, International Astronautical Conference (IAC), Paris, France, September 2022. [(Access)](Surface-Ops-IAC-2022)
01.  ❌ `2022/04/01` (ST Academy) G. Chamitoff, **_Human Spaceflight and the Space Teams Mission Design STEM Challenge_**, FASESA Conference - Increasing Student Interest and Engagement in Space Exploration, Johannesburg,  April, 2022. [(Access)](ST-Academy-FASESA-2022)
01.  ❌ `2022/03/01` (Sim Development UI) W. Young, P. Zhong, C. Jakubik, N. McHenry, G. Chamitoff, **_Simulation Builder, Analysis, and Development (SimBAD) Toolkit for Human Spaceflight Operation Training using the SpaceCRAFT Simulation Platform_**, IEEE Aerospace Conference, Big Sky, Montana, MT, March 2022. [(Access)](SimBAD-IEEE-Aero-2022)
01.  ❌ `2021/03/01` (VR-Enhanced Exercise) N. Keller, N. McHenry, C. Duncan, A. Johnston, R. Whittle, E. Koock, S. Bhattacharya, G. De La Torre, L. Ploutz-Snyder, M. Sheffield-Moore, G. Chamitoff, A. Diaz-Artiles, **_Augmenting Exercise Protocols with Interactive Virtual Reality Environments_**, IEEE Aerospace Conference, Big Sky, Montana, MT, March 2021. [(Access)](VEEP-IEEE-Aero-2021)
01.  ❌ `2021/03/01` (XR Telepresence for Robotics) N. McHenry, P. Zhong, J. Cox, M. Amiscaray, J. Spencer, K.C. Wong, G. Chamitoff, **_Predictive Extended Reality Telepresence for Robotic Operations in Space_**, IEEE Aerospace Conference, Big Sky, Montana, MT, March 2021. [(Access)](XR-Telepresence-IEEE-Aero-2021)
01.  ❌ `2021/01/01` (VR Crew Training Methods) W. Young, E. Koock, C. Duncan, G. Chamitoﬀ, A. Diaz-Artiles, **_Determining the Eﬀectiveness of Virtual Reality Training Methods for Pre-Flight and On-Orbit Spaceﬂight Missions, AIAA Science and Technology Forum and Exposition_**, Nashville, TN, Jan 2021. [(Access)](VR-Training-AIAA-SciTech-2021)
01.  ☑️ `2020/12/01` (ST Software Architecture) C. Jakubik, A. Johnston, P. Zhong, N. McHenry, G. Chamitoff, **_SpaceCRAFT VR: an Event-Driven, Modular Simulation Platform with Fully Asynchronous Physics_**, AIAA Science and Technology Forum and Exposition, Nashville, TN, Jan 2021. [(Access)](Platform-Paper-AIAA-SciTech-2021)
01.  ☑️ `2020/10/01` (Planet Surface Rendering) D. Fisher, M. McCarthy, C. Jakubik, P. Zhong, W. Smonko, K. Mares, G. Chamitoff, **_Accurate Planetary Mesh Generation in Full-Scale Simulation Environments_**, IEEE Conference on Scientific Visualization (SciVis), Salt Lake City, Utah, Oct 2020. [(Access)](Planet-Paper)
01.  ❌ `2020/03/01` (GAN-based Surface Detail Generation) S. Bhattacharya, Z. Summers, A. Panchal, E. Koock, N. McHenry, G. Chamitoff, **_Using GANs to Generate Random Surface Materials for High Fidelity Low Altitude Imaging Simulations_**, IEEE Aerospace Conference, Big Sky, MT, March 2020. [(Access)](GAN-Surface-IEEE-Aero-2020)
01.  ❌ `2020/01/01` (VR Crew Training Methods) N. McHenry, T. Hunt, W. Young, A. Gardner, U. Bhagavatula, B. Bontz, J. Chiu, G. Chamitoff, A. Diaz-Artiles, **_Evaluation of Pre-Flight and On Orbit Training Methods Utilizing Virtual Reality_**, AIAA Science and Technology Forum and Exposition, Orlando, FL, Jan 2020. [(Access)](VR-Training-AIAA-SciTech-2020)
01.  ❌ `2020/01/01` (SLAM Simulation with Realistic Rendering) A. Bettens, B. Morrell, M. Coen, N. McHenry, X. Wu, P. Gibbens, G. Chamitoff, **_Unreal Navigation: Simulation Software for testing SLAM in Virtual Reality_**, AIAA Science and Technology Forum and Exposition, Orlando, FL, Jan 2020. [(Access)](SLAM-AIAA-SciTech-2020)
01.  ❌ `2020/01/01` (VR-Enhanced Exercise) N. Keller, R.S. Whittle, N. McHenry, S. Bhattacharya, C. Duncan, E. Koock, L. Ploutz-Snyder, G. de la Torre, M. Sheffield-Moore, G. Chamitoff, A. Diaz-Artiles, **_Augmenting Exercise Protocols with Interactive Virtual Reality Environments_**, Human Research Program Investigator’s Workshop Conference, Galveston, Jan 2020. [(Access)](VEEP-HRP-IWS-2020)
01.  ❌ `2019/01/01` (Rendering for testing Star Trackers) N. McHenry, T. Hunt, D. Mortari, G. Chamitoff, **_Virtual Reality As a Testbed for Star Tracker Algorithms_**, AIAA Science and Technology Forum and Exposition, San Diego, January 2019. [(Access)](Star-Trackers-AIAA-SciTech-2019)
01.  ❌ `2018/05/01` (ST Concept and Architecture) N. McHenry, R. Hogan, M. Coen, M. Holub, B. Morrell, G. James, G. Chamitoff, **_SpaceCRAFT: A Virtual Reality Sandbox and Open-Source Mission Simulation Platform_**, SpaceOps 2018, Marseilles, France, May 2018. [(Access)](SpaceCRAFT-SpaceOps-2018)
01.  ❌ `2017/09/01` (ST Concept and Architecture) R. Hogan, N. McHenry, M. Coen, B. Morrell, G. Chamitoff, **_SpaceCRAFT: A Virtual Reality Sandbox Environment_**, International Astronautical Congress, Adelaide, Australia, September 2017 [(Access)](SpaceCRAFT-IAC-2017)
01.  ❌ `2017/09/01` (ST Concepts) N. McHenry., R. Hogan, E. Abdou, M. Coen, B. Morrell, T. Zochowski, G. Chamitoff, **_Virtual Reality Multi-User Space System Mission Design and Simulation: Engaging the Public Through Open-Source Collaboration_**, International Astronautical Congress, Adelaide, Australia, September 2017 [(Access)](SpaceCRAFT-IAC-2017)
01.  ❌ `2017/09/01` (ST Concepts) E. Abdou, Y. Zochowski, B. Morrell, G. Chamitoff, X. Wu, N. McHenry, R. Hogan, M. Coen, **_SpaceCRAFT: Endeavouring Towards A Martian Virtual Reality for Mission Operation Evaluation_**, International Astronautical Congress, Adelaide, Australia, September 2017 [(Access)](SpaceCRAFT-IAC-2017)
01.  ❌ `2017/01/01` (VR Situational Awareness for Robotics) V. Goecks, G. Chamitoff, S. Borissov, A. Probe, et al., **_Virtual Reality for Enhanced 3D Astronaut Situational Awareness During Robotic Operations in Space_**, AIAA SciTech Conference, Grapevine, Texas, January 2017. [(Access)](VR-SA-AIAA-SciTech-2017)

### Space Teams Academy (Educational software program)
01.  ☑️ `2023/10/21` (ST Academy Results) F. Arias, E. Koock, G. Chamitoff, **_From Classroom to Cosmos: The Impact of Space Teams Academy on Engineering Education_**, Frontiers in Education (FIE) Conference, College Station, Oct 18-21, 2023. [(Access)](ST-Academy-FIE-2023)
01.  ☑️ `2023/01/01` (ST Academy Results) E. Koock, F. Arias, C. Duncan, G. Chamitoff, **_Space Teams STEM Competition: Outcomes and Efficacy_**, AIAA Science and Technology Forum and Exposition, National Harbor, MD, Jan 2023. [(Access)](ST-Academy-AIAA-SciTech-2023)
01.  ❌ `2021/01/01` (ST Academy) A. Sein, C. Duncan, P. Zhong, E. Koock, W. Lee, C. Jakubik, N. McHenry, J. Spencer, G. Chamitoff, **_STEM Education Through Virtual Space System Design Competitions_**, AIAA Science and Technology Forum and Exposition, Nashville, TN, Jan 2021. [(Access)](ST-Academy-AIAA-SciTech-2021)

### Related Non-Space-Teams Work
01.  [List of non-Space-Teams-related ASTRO lab publications.](Non-ST-ASTRO-Publications)
01.  ❌ `2023/03/01` (AR EVA Suit UI) C. Pouwels, N. McHenry, I. Gomez, G. Chamitoff, A. Diaz Artiles, **_Applications of Augmented Reality for Extravehicular Activity: Field Results from the Implementation of SCOUT Assistant on EVA Spacesuits_**, Acta Astronautica, March 2023. [(Access)](SCOUT-Acta-Astronautica-2023)
01.  ❌ `2022/10/28` (AR EVA Suit UI) L. Davis, N. McHenry, M. Carrera, L. Brady, K. Mayorga, B. Balthazor, I. Gomez, G. Chamitoff, A. Diaz-Artiles, **_Remote virtual whiteboard assistance for improving task performance during lunar surface operations_**, Virtual Reality 26, 559–570 (2022). https://doi.org/10.1007/s10055-021-00596-1 [(Access)](SCOUT-Virtual-Reality-2022)
01.  ❌ `2022/10/01` (ISRU Mission Design and Analysis) C. Erwin, C. Jakubik, B Mathews, K. Mabe, D. Robledo, L. McFarling, N. Manavi, G. Chamitoff, **_Autonomous Rover Mission Design for Lunar ISRU H2O Extraction_**, ASCEND, Las Vegas, Oct 2022. [(Access)](Lunar-ISRU-AIAA-Ascend-2022)
01.  ❌ `2022/09/01` (AR EVA Suit UI) C. Pouwels, N. McHenry, I. Gomez, G. Chamitoff. A. Diaz Artiles, **_Applications of Augmented Reality for Extravehicular Activity: Field Results from the implementation of SCOUT Assistant on EVA Spacesuits_**, International Astronautical Conference (IAC), Paris, France, September 2022. [(Access)](SCOUT-IAC-2022)
01.  ❌ `2022/03/01` (AR EVA Suit UI) N. McHenry, L. Brady, J. Vives-Cortes, E. Cana, I. Gomez, M. Carrera, K. Mayorga, J. Mustafa, G. Chamitoff, A. Diaz-Artiles, **_Adaptive Navigation for Lunar Surface Operations Using Deep Learning and Holographic Telepresence_**, IEEE Aerospace Conference, Big Sky, Montana, MT, March 2022. [(Access)](SCOUT-IEEE-Aero-2022)
01.  ❌ `2020/03/01` (AR EVA Suit UI) N. McHenry, L. Davis, I. Gomez, N. Coute, N. Roehrs, C. Villagran, G. Chamitoff, A. Diaz-Artiles, **_Design of an AR Visor Display System for Extravehicular Activity Operations_**, IEEE Aerospace Conference, Big Sky, Montana, MT, March 2020. [(Access)](SCOUT-IEEE-Aero-2020)


> WIP conversion to new format
01.  ☑️ `2022/08/01` [Nikita Beebe Thesis - Astrogation AR Interface](Nikita-Beebe-Thesis)
01.  ❌ `2022/00/00` [William Young Thesis - SimBAD](SimBAD-Thesis)
01.  ❌ `2021/00/00` [Michael McCarthy Thesis - Prox Ops w/ Obstacle Avoidance](Michael-McCarthy-Thesis)

