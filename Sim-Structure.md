| [The Fundamentals](Home#the-fundamentals) → Sim Structure |
|------------------------------------|

### Up to date for Platform 0.17.0

Written by Connor Jakubik

---

# Summary

The Space Teams Platform source code is a large, complex project, but the portions of the software that the user is meant to interact with are built to follow intuitive design patterns. Space Teams uses an architecture somewhat similar to the [Entity-Component-System (ECS) pattern](https://en.wikipedia.org/wiki/Entity_component_system). Space Teams Entities are unique objects representing something that exists in the simulation. Space Teams Parameters are similar to ECS components. Parameters hold all the **state** of the simulation, in key-value ParamMap data structures. Parameters can hold values of all variable types, including arrays, nested parameter maps, references to Entities, and more. Each Entity has parameters Space Teams Systems hold all of the **behavior** of the simulation. Systems are applied to Entities, and they typically have zero or very few dependencies on other Systems.

# Simulation Software Components

The Space Teams Platform is structured as a distributed system of applications (nodes), where the simulation data is replicated on all nodes, and modifications to simulations state are transmitted to other nodes to be eventually consistent. The _Compute_Server_ is where all C++-defined simulation behavior (C++ Systems) is executed. _SpaceCRAFT_, the Unreal Engine client program, is where any 3D graphics and sim interaction happens, including flat-screen and VR. 

> Work in progress.

### While it is a little out of date, for now you can read the [AIAA 2021 paper about the Platform](Platform-Paper-AIAA-SciTech-2021).