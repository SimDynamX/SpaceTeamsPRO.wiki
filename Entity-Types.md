| [The Fundamentals](Home#the-fundamentals) → Entity Types |
|------------------------------------|

### Up to date for Platform 0.28.0

Written by Connor Jakubik.

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Sim-Structure
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/The-Parameter

---

# Entity Types

Entities are spawned in different ways depending on their type. Different programs in the Platform handle Entity Types differently. The following describes the significance of each Entity Type as specified in a `Sim Config` or `Entity Template` / `Entity Config`. Besides `FromTemplate` and `Assembly`-related types, these only become significant in our Unreal Engine (UE) client program.

### `Data`
  * Minimal, parameters only.
  * No physical representation in the simulation.
    * Dynamics functions like `getLocation()`, `setVelocity()`, etc are invalid and will cause an error.
  * No `#Data` parameters section.
  * Any unrecognized Entity type will load as a `Data` type.

### `FromTemplate`
  * This type only exists for loading purposes; you will never encounter an actual loaded Entity with type `FromTemplate`; only maybe an `EntityConfig`.
  * The name (`#Required`/`Name`) of this FromTemplate Entity will be used in place of the name on the Entity Config that is loaded.
  * `#FromTemplate` required parameters:
    * `Source_Path`: a `string` with the filepath (relative to the Platform root directory) to an Entity Config to load.
      * See [Entity Config Documentation](The-Entity-Config).
    * (Optional) `ParamOverrides`: a param map that you can put parameters in to either overwrite or add onto the loaded template's parameters, including special parameters such as type.

### `Object`
  * Uses a `UStaticMesh` (Unreal Engine static mesh - 3D model with a default material applied) as its physical representation.
  * These static mesh assets are included by SimDynamX into Platform releases.
  * `#Object` required parameters:
    * `Mesh_Path`: a `string` with the results of pasting after doing `Right Click`->`Copy Reference` on a Static Mesh asset in the Content Browser.
  * Uses the `Graphics`/`Scale` parameter to set scale.

### `Object_Loaded`
  * Uses a runtime-loaded GLTF / GLB 3D model as its physical representation.
  * `#Object_Loaded` required parameters:
    * `Mesh_Path`: a `string` with the filepath to the GLTF-formatted file to load. `.gltf` and `.glb` are supported.
      * Core assets: `Core/`...path to the file in ST install directory.
        * Example: `Core/SharedData/SCAssets/LoadableMeshes/SpaceX_Starship/SpaceX_Starship.gltf`
      * Local assets: `Local/`...path to the file inside Local Assets folder
        * Example: `Local/Repos/MySpaceshipStuff/Soyuz1.glb`
    * If the mesh has material assignments that aren't part of the core library of materials, those can use a combination of numbers and imported images defined through parameters.
      * See [`Object_Loaded`-specific documentation](Runtime-Model-Import)


### `Planet`
  * Procedural-Mesh-Generation Planet.
  * `#Planet` required parameters:
    * There are TONS of required parameters; I recommend using a `FromTemplate` type and pointing its `Source_Path` to a Planet Entity Config.
    * TODO list out the required parameters

### `BP`
  * Uses a Blueprint subclass of `Entity_Impl` (C++ `AEntity_Impl`) (or subclasses thereof) as its physical representation.
  * Type name can also be `UI`, for backwards compatibility
  * `#BP` required parameters:
    * `BP_Path`: a string with the results of pasting after doing `Right Click`->`Copy Reference` on a Blueprint asset in the Content Browser.
      * _**(NOTE): BP_Path requires you to edit this to remove the `Blueprint'` prefix, and replace the end `'` with `_C`.**_

### `Pawn`
  * Uses a Blueprint subclass of `Entity_Pawn` (C++ `AEntity_Pawn`) (or subclasses thereof) as its physical representation.
  * This entity can be possessed by a user, and assuming things are set up correctly (usually by a PreSimConfigurator), this Entity will work properly in a multiuser simulation.
  * `#Pawn` required parameters:
    * `BP_Path`: a string with the results of pasting after doing `Right Click`->`Copy Reference` on a Blueprint asset in the Content Browser.
      * _**(NOTE): BP_Path requires you to edit this to remove the `Blueprint'` prefix, and replace the end `'` with `_C`.**_
    * `Role_Name`: a string, how this Pawn appears on a Role Picker.
    * `Is_Possessed`: a bool, set to `false` initially, that tracks whether any of the clients in a multiuser sim have taken ownership of this pawn.
    * `Username`: a string, set to `"(No User)"` initially, that indicates the username of the client that takes ownership of this pawn.
    * `GraphicsFrame`: an EntityRef to the Entity which this Pawn uses the body-fixed frame of as a Graphics Frame. If you possess (switch control to) this pawn, the Graphics Frame will be changed to match this Entity. More details in [reference frames docs](ReferenceFrames).

### `Camera`
  * Since v0.27.4.
  * Move this entity into place by setting its location/rotation, resident frame. Capture an image using C++ or Python functions:
    * C++: `st_camera::CaptureImage()` and `st_camera::OnImageReceived()`
    * Python: `st.CaptureImage()` and `st.OnImageReceived()`
  * No `#Camera` parameters section.

### `Assembly`
  * This (WIP) type is similar to a `FromTemplate` type, except this `Assembly`-type Entity will be kept during the simulation.
  * An assembly defines Subparts as well as Edges.
    * Subparts are similar to FromTemplate type, and all get loaded in "with" this assembly entity. As of v0.28.0, rigid physical connection to the parent Assembly entity is assumed.
    * Edges define connections between Subparts. All edges have a To and a From EntityRef, a 
  * Upon spawning its subparts, this Assembly will hold `EntityRef` parameters to them in each of the `#Assembly`/`Subparts`/`<subpart name>`/`Ref` locations.
  * Upon spawning its edges, this Assembly will hold `EntityRef` parameters to them in each of the `#Assembly`/`Edges`/`<edge name>`/`Ref` locations.
  * NOTE: the parameters that are defined in `#Assembly`/`Subparts`/`<subpart name>`/ and `#Assembly`/`Edges`/`<edge name>`/ are only the INITIAL values of those parameters. The real values that are updated by the sim are in the parameters of the separate Entity referred to by `"Ref"`.
  * `#Assembly` required parameters:
    * `Subparts`: a param map with a nested param map for each Subpart of this Assembly
    * Required parameters for each Subpart:
        * `Source_Path`: a `string` with the filepath (relative to the Platform root directory) to this Entity Template to load.
        * (Optional) `ParamOverrides`: a param map that you can put parameters in to either overwrite or add onto the loaded template's parameters, including special parameters such as type.
        * `Rel_Location`: a `doubleV3` with the location of this subpart relative to its parent.
        * `Rel_Rotation`: a `doubleV4` with the quaternion rotation of this subpart relative to its parent.
        * `Socket`: an `int32` that denotes which of the parent's sockets the subpart occupies, and is -1 if the subpart does not occupy a socket.
        * `Attachment`: a `string` that matches one of a set of possible ways this subpart is attached to its parent: (TODO).
    * `Edges`: a param map with a nested param map for each Edge of this Assembly
    * Required parameters for each Edge:
      * > (WIP)

### `Edge`
  * Edge on an Assembly.
  * Cannot be directly created from a sim config.
  * No `#Edge` parameters section.
  * Read above for details.

We may add more Entity types in the future. The variable type for the `type` field is a string, so unfamiliar entity types on a certain client program can still be parsed without error.