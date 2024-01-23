| [The Fundamentals](Home#the-fundamentals) → Sim Structure |
|------------------------------------|

### Up to date for Platform 0.17.0

Written by Connor Jakubik

---

# Summary

The Space Teams Platform source code is a large, complex project, but the portions of the software that the user is meant to interact with are built to follow intuitive design patterns. Space Teams uses an architecture somewhat similar to the [Entity-Component-System (ECS) pattern](https://en.wikipedia.org/wiki/Entity_component_system). Space Teams Entities are unique objects representing something that exists in the simulation. Space Teams Parameters are similar to ECS components. Parameters hold all the **state** of the simulation, in key-value ParamMap data structures. Parameters can hold values of all variable types, including arrays, nested parameter maps, references to Entities, and more. Each Entity has parameters Space Teams Systems hold all of the **behavior** of the simulation. Systems are applied to Entities, and they typically have zero or very few dependencies on other Systems.

# Simulation Software Components

The Space Teams Platform is structured as a distributed system of programs (nodes), where the simulation data is replicated on all nodes, and modifications to simulation state are transmitted to other nodes to be eventually consistent. The _Compute_Server_ is where all C++-defined simulation behaviors (C++ Systems) are executed. _SpaceCRAFT_, the Unreal Engine client program, is where any 3D graphics and sim interaction happens, including flat-screen and VR. Additional programs are started for things such as Python Systems. In all programs in the Platform, a copy of all of the Entities / Parameters exists. The general assumption for programs is that they can treat their copy of the simulation Entities and Parameters as the up-to-date current state of the simulation, as the change-replication happens in the background.

# Time-based Extrapolation

Space Teams differs from other simulation platforms in that it has no "main loop", "tick numbers", or "synchronization points". All programs and threads within those programs are meant to operate with a completely independent timing scheme. To interact with the running sim, any thread establishes a "now simtime" by reading the sim clock, which is then used as the timestamp on any state changes that happen on that thread. For reading time-sensitive state such as location and orientation of an Entity, the thread uses time-based extrapolation to compensate for the difference between the now simtime and the timestamp of the existing state values. This timestamping and extrapolation approach results in time-corrected and smooth state values being available anywhere in the simulation platform, despite underlying network and compute time instability.

> Work in progress.

### While it is a little out of date, for now you can read the [AIAA 2021 paper about the Platform](Platform-Paper-AIAA-SciTech-2021).