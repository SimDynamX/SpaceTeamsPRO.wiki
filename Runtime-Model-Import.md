| [Simulation Development Workflow](Home#simulation-development-workflow) → Importing 3D Models |
|------------------------------------|

### Up to date for Platform 0.30.0

Written by Connor Jakubik

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Entity-Types

---
# Importing 3D Models
Space Teams provides a 3D Model and Texture import functionality to allow users to use their own CAD and graphics work in their sims. The entity type `Object_Loaded` is used to create an entity with an imported mesh as its body. As of v0.28.0, only the GLTF format is supported (both .glb and .gltf).

> NOTE: The previous method of model import was the `Entity_Loaded_BP` `BP`-type entity. `Object_Loaded` is an improved replacement that takes in the same models, with somewhat different parameter layout.

## Core library of materials
| Name | 
| --- |
| M_Metal_Aluminum         |
| M_Metal_Aluminum_Brushed |
| M_Metal_Aluminum_Coated  |
| M_Metal_Dark			   |
| M_PlasticWhite		   |
| M_PlasticGray			   |
| M_PlasticBlue			   |
| M_Metal_Black			   |
| M_Light				   |
| M_Foil_Gold			   |
| M_Metal_Brown			   |
| M_Metal_Brass			   |
| M_Radiator			   |
| M_Solar_Panel			   |
| M_Metal_Green			   |
| M_Metal_Red			   |
| M_Glass				   |
> WIP

## Blender Material Slot Setup
> WIP

## Blender Export Settings
1. When you are ready to export your model, go to `File > Export` and select `glTF 2.0 (.glb/.gltf)`. If you only want certain objects to be exported, select them before doing this.

![image](https://github.com/user-attachments/assets/b2b8a87c-df65-45ed-b15c-e68172048ca7)

2. The recommended export settings are: 
> WARNING: As of v0.30.0, the rotation of imported meshes seems to act like this:
> - `+Y Up` true: Mesh is rotated 90 degrees around X axis compared to expected pose based on Blender view.
> - `+Y Up` false: Mesh is rotated 180 degrees around X axis compared to expected pose based on Blender view. From this, you can use the `RotateX` parameter to add an additional rotation to the mesh to compensate.
> Further testing, fixes, and documentation will be done soon.

![image](https://github.com/user-attachments/assets/ab74087c-e265-498c-92a9-60100fed966d)

3. It's recommended to limit the export to visible objects (second checkbox under `Include`). This ensures no unwanted invisible objects accidentally get exported.
4. Under `Data > Material` ensure that the `Materials` dropdown is set to `Export`---not doing this will result in your model not having the right material slots, and consequently being rendered as a blank material.

---

# `Object_Loaded` Entity type parameters
In the Entity with `"Type": "Object_Loaded"`, the `#Object_Loaded` param map holds the parameters that are used to import the mesh.

### `#Object_Loaded` Required Parameters:
* `Mesh_Path`: a `string` with the filepath to the GLTF-formatted file to load. `.gltf` and `.glb` are supported.
  * Core assets: `Core/`...path to the file in ST install directory.
    * Example: `Core/SharedData/SCAssets/LoadableMeshes/SpaceX_Starship/SpaceX_Starship.gltf`
  * Local assets: `Local/`...path to the file inside Local Assets folder
    * Example: `Local/Repos/MySpaceshipStuff/Soyuz1.glb`
* `Scale3D`: a `doubleV3` of x,y,z axis scale which is applied to the mesh

### Optional parameters
* `RotateX`: a `bool`, which if present and `true`, rotates the mesh by 180 degrees on the entity X axis.

### Materials
* If the GLTF has any mesh sections with materials assigned to them that do not match with our Core Library of materials, the `Materials` param map in the `#Object_Loaded` map is checked for a user-configured material.
* The name of the material, which would match with the material assignment on a mesh section, is the param map name inside `Materials`.
* Inside each Material map, there are several possible inputs for material information. These inputs are described in further detail below.
  * Each input can contain either a `double`, `doubleV3`, or `string` value, or sometimes can be omitted.
  * If a `double` value exists, it is used as a 0 to 1 fraction of black to white; this value is applied equally to every channel of the input.
  * If a `doubleV3` value exists, its _x_, _y_, and _z_ values are passed directly to the Red, Green, and Blue channels as 0 to 1 fractions. The Alpha channel, if it exists, is assumed to be 1 (fully opaque).
  * If a `string` value exists, the string is used as a filepath to load an image as a Texture for the material.
    * Valid file types: `jpg`, `png`, some others. 
      * > NEEDS VALIDATION
    * Must be 8 bits per channel. The 8-bit 0-255 scale maps to 0 to 1 for the channel value.
      * > NEEDS VALIDATION
    * Best performance if image resolution is a power-of-2 size square.
    * Filepath rules:
      * Core assets: `Core/`...path to the file in ST install directory.
        * Example: `Core/SharedData/SCAssets/LoadableMeshes/Gateway/International_Habitation_Module_metallic.jpg`
      * Local assets: `Local/`...path to the file inside Local Assets folder
        * Example: `Local/Repos/MySpaceshipStuff/Soyuz1.png`
  * If the value does not exist, or an error occurs, the default value is used.
* List of material channels:
  * `Albedo`
    * Base Color of the object.
    * Required (will log an error if missing)
    * Default: Magenta (`1.0, 0.0, 1.0`)
  * `Metallic`
    * How metal-like the object is.
      * `0.0` represents a non-metal (plastic, rock, sand, etc.)
      * `1.0` represents a metal (copper, aluminum, etc.)
      * Values between `0.0` and `1.0` are not recommended, as they rarely represent physical materials. For "metallic paint" materials, a "clear coat" implementation is necessary; however, this is currently unsupported.
    * Default: `0.0`
  * `Roughness`
    * How rough the surface is at a small scale. 0 is mirror-like. 1 is completely diffuse.
    * Default: `0.5`
  * `Normal`
    * Surface-relative vector defining per-pixel surface normal vector, to be used for shading.
      * No deviation from the geometry normal vector: `0.0, 0.0, 1.0`, or blue
      * Any red/green (x/y) components: surface is angled away from the geometry normal at that pixel.
    * Space Teams PRO uses the "DirectX" convention for normal maps (the other option is "OpenGL," which will result in a flipped y-direction for all normals).
    * Default: Use geometry normal vector (`0.0, 0.0, 1.0`)
  * `Emissive`
    * Emitted light from the surface in red, green, and blue channels
    * 1 is 1 nit, possible to go far above 1.
    * NOTE: The light from emissive surfaces doesn't light the scene as effectively as the "real" light sources in the scene (sunlight, point and spotlights that are added in the sim, etc).
    * Default: Zero light emitted (`0.0, 0.0, 0.0`)

Example:
```json
        "#Object_Loaded": {
      "Scale3D": [ "doubleV3", 100.0, 100.0, 100.0 ],
      "Mesh_Path": "SharedData/SCAssets/LoadableMeshes/GatewayNew/Models/iHAB.glb",
      "Materials": {
        "iHab_main": {
          "Albedo": {
            "Source": "Core/SharedData/SCAssets/LoadableMeshes/GatewayNew/Textures/iHAB_main_BaseColor.png-iHAB_main_Alpha.png",
            "Channels": "RGBA",
            "UV_Scale": [ "doubleV2", 1.0, 1.0 ]
          },
          "Metallic": {
            "Source": "Core/SharedData/SCAssets/LoadableMeshes/GatewayNew/Textures/iHAB_main_Metallic.png-iHAB_main_Roughness.png",
            "Channels": "B"
          },
          "Roughness": {
            "Source": "Core/SharedData/SCAssets/LoadableMeshes/GatewayNew/Textures/iHAB_main_Metallic.png-iHAB_main_Roughness.png",
            "Channels": "G"
          },
          "Normal": {
            "Source": "Core/SharedData/SCAssets/LoadableMeshes/GatewayNew/Textures/iHAB_main_Normal.png",
            "Channels": "RGB"
          }
        },
      }
    },
```