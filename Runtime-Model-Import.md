| [Simulation Development Workflow](Home#simulation-development-workflow) → Runtime Model Import |
|------------------------------------|

### Up to date for Platform 0.28.0

Written by Connor Jakubik

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Entity-Types

---
# Runtime Model Import
Space Teams includes many 3D models as a baseline, but it needs to support runtime 3D model loading to 
  * `#Object_Loaded` required parameters:
    * `Mesh_Path`: a `string` with the filepath to the GLTF-formatted file to load. `.gltf` and `.glb` are supported.
      * Core assets: `Core/`...path to the file in ST install directory.
        * Example: `Core/SharedData/SCAssets/LoadableMeshes/SpaceX_Starship/SpaceX_Starship.gltf`
      * Local assets: `Local/`...path to the file inside Local Assets folder
        * Example: `Local/Repos/MySpaceshipStuff/Soyuz1.glb`