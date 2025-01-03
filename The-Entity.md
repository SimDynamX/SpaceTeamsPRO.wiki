| [The Fundamentals](Home#the-fundamentals) → The Entity / Entity Types |
|------------------------------------|

### Up to date for Platform 0.28.0

Written by Connor Jakubik.

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Sim-Structure
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/The-Parameter

---

# The Entity

## What is an Entity?

An `Entity` (class definition in internal SimDynamX repo: [Entity_Base.h](https://github.com/SimDynamX/SC_Platform/blob/master/Compute_Server/server/Entity_Base.h)) is an object in the simulation. An Entity contains Parameters, which define everything there is to know about that Entity. Entities are either defined in the Sim Config or added during the simulation by an `AddEntity` function call.

`Entity` is a subclass of `GenParamMap` (explained in [The Parameter wiki doc](The-Parameter)). The parameters held in an Entity's ParamMap define the entire sim representation of that Entity.

Each Entity has an `id` in UUID format, which uniquely identifies that entity. The UUID is generated from an integer if the entity was in the sim config, and generated with randomness if the entity is added to the sim. 

Each entity has a `Type`, which affects how this Entity is constructed depending on the program that is loading it. The Compute_Server has almost no distinction in behavior between types, and the SpaceCRAFT application treats each type differently to set up graphics and interaction functionality. For example, a `Planet`-type Entity will be constructed with code that handles procedural 3D planet surface rendering.

Each entity has a `Name`, which is either specified in the sim config or supplied as part of the `EntityConfig` for the `AddEntity()` function call. Entity names are used for creating EntityRef values in a sim config, and show in various sim UI, so we typically like to keep them deduplicated, even though the `id` of each entity is enough to uniquely identify it. We may change this later to ensure no duplicate names.

---

# Entity Common Parameters

These parameter keys correspond to standardized parameters that are used across Space Teams to control sim functionality. Some of these parameters are wrapped with get/set functions in the `Entity_Base` class. If those functions exist, they should be used in place of directly accessing parameter values, as they may have extra side effects and error handling.

## Basic 
- `#Required`/`Name` (string)
  - Sets the `name` on the Entity.
  - Functions: `getName()`
- `#Required`/`Type` (string)
  - Sets the `type` on the Entity.
  - Functions: `getType()`
- `#Required`/`Systems` (JSON array of string)
  - Not parsed as a parameter; used only in the Sim Config. Assigns Systems on this Entity.
  - Unused in an EntityConfig (as of v0.28.0)

## Dynamics & Propagation Types
The `PropagationType` of an entity controls how the entity 3D graphics representation moves with respect to its parameters.
- `Dynamics`/`PropagationType` (string)
  - Sets what PropagationType the Entity uses.
  - Functions: `getPropagationType()`, `setPropagationType()`
  - Default: `NoPropagation`.
  - Typically, most entities should use `ComputeAcceleration`.
  - **Propagation Types**:
    - (Most common types have * next to them)
    - `* NoPropagation`: The entity does not have a meaningful location or physics state, and doesn't get moved in a 3D client program like SpaceCRAFT. Trying to set a location, for example, on an entity with this propagation type is invalid.
    - `ComputePosition`: 
      - The entity has a meaningful location / physics state. 
      - Motion of the entity is assumed to be propagated (actually updating location, etc) in the Compute_Server (in a System). 
      - 3D client programs react to only Location and Rotation parameters of this Entity.
    - `ComputeVelocity`: 
      - The entity has a meaningful location / physics state. 
      - Motion of the entity is assumed to be propagated in the Compute_Server (in a System). 
      - 3D client programs react to only Location, Velocity, Rotation, and AngVelocity parameters of this Entity.
    - `* ComputeAcceleration`: 
      - The entity has a meaningful location / physics state. 
      - Motion of the entity is assumed to be propagated in the Compute_Server (in a System). 
      - 3D client programs react to Location, Velocity, Acceleration, Rotation, AngVelocity, and (partially) AngAcceleration parameters of this Entity.
    - `ComputeJerk`: (Unimplemented) 
      - The entity has a meaningful location / physics state. 
      - Motion of the entity is assumed to be propagated in the Compute_Server (in a System). 
      - 3D client programs react to Location, Velocity, Acceleration, Rotation, AngVelocity, and (partially) AngAcceleration parameters of this Entity.
    - `Clientside_FreeBody`: (Unimplemented) 
      - The entity has a meaningful location / physics state. 
      - Motion of the entity is assumed to be propagated in a client program like SpaceCRAFT.
      - The 3D client program that "possesses" (takes responsibility for controlling) this Entity feeds its physics state back into parameters. The entity is assumed to be a free body whose dynamics react to applied forces, torques, impulses, etc from other parts of the sim.
      - All other programs in the sim receive and react to these parameters to match the motion of this Entity.
    - `* Clientside_PawnControl`: 
      - The entity has a meaningful location / physics state. 
      - Motion of the entity is assumed to be propagated in a client program like SpaceCRAFT.
      - The 3D client program that "possesses" (takes responsibility for controlling) this Entity feeds its physics state back into parameters. The entity may or may not have a specialized motion implementation that ignores physics for usability as a user-controlled "Pawn".
      - All other programs in the sim receive and react to these parameters to match the motion of this Entity.
    - `PhysXInteractible`: (Unimplemented)
    - `CoordinateFrame_Static`: (Unimplemented)
- `Dynamics`/`IsRebaseCenter` (bool)
  - Also aliased as `Dynamics`/`ControlledObject`.
  - Functionality unnecessary and removed as of v0.25.0.
  - Set one entity as true for this to have coordinate rebasing be centered around it.

### Necessary for all PropagationTypes besides NoPropagation
- `Dynamics`/`ResidentFrame` (`EntityRef`)
  - Chooses a body-fixed frame of an Entity to be the coordinate basis to express all dynamics parameters on this Entity.
  - For example, if you set a ResidentFrame of Mars for an entity, and set its location to [1.1 * Mars Radius, 0, 0], the Entity will start at 0,0 Latitude/Longitude above the surface.
  - Functions: `getResidentFrame()`, `setResidentFrame()`
  - Default: Sim Base Frame
    - Highly recommended to always use a ResidentFrame that is not defaulted.
- `Location`, `Rotation`, `Velocity`, `AngVelocity`, `Acceleration`, `AngAcceleration`
  - All of type `doubleV3` besides `Rotation` which is `doubleV4`
  - These are the state parameters of an Entity. They are used in combination with their sim timestamp to extrapolate the state of an Entity.
  - **Almost always, these are not directly get/set; use Reference Frame-aware Entity `getLocation()`, `getRotation()`, `setLocation()`, `setRotation()`, etc functions instead.**
  - The parameter values are expressed in the Resident Frame.
  - `Rotation` is a `x,y,z,w` Hamilton quaternion, corresponding to the passive Transformation matrix (as opposed to active Rotation matrix) from the ResidentFrame to the body frame of this Entity.
  - `Rotation` `w` value is the scalar term, and our core code typically normalizes the quaternion to have a positive `w` term when getting/setting a quaternion in Space Teams.
  - `AngVelocity` is a 3-vector where the vector direction is the axis of rotation, and the magnitude of the vector is the speed of the right-handed rotation around that axis in radians per second.
  - Some dynamics math assumes body axes rates for angular velocity. Note that `getAngVelocity()` and `setAngVelocity()` are set up to reference an external body as the frame of reference for the angular velocity to be with respect to and/or expressed in.


### Necessary for RigidBodyPropagator
- `Dynamics`/`Mass` (`double`)
  - Body mass
  - Functions: `getMass()`, `setMass()`
    - Not forcibly synchronized with Inertia.
  - Default: 1 kg
- `Dynamics`/`Inertia_BodyFixed` (`doubleM3x3`)
  - Body inertia tensor
  - Functions: > (WIP)
    - Not forcibly synchronized with Mass.
  - Default: 1-meter homogenous sphere with total mass from Mass parameter.
  - Expressed In: Body Axes, kg * m^2
  - NOTE: RigidBodyPropagator currently assumes the entity body axes origin is co-located with the center of mass. 
  - > TODO check on if this could be accounted for by inertia tensor changes alone or would require continuously computing parallel axis theorem.
- `Dynamics`/`Force` (`doubleV3`)
  - A single parameter that can be get/set using Entity functions `get`/`setForce`. This is used as an "external force" by propagators such as `RigidBodyPropagator`.
  - Limitation: Must sum external forces elsewhere then apply to the entity in one place, with the exception of forces included in the propagator code itself.
  - Default: Zero vector
  - Expressed In: Resident Frame, N
- `Dynamics`/`Torque` (`doubleV3`)
  - A single parameter that can be get/set using Entity functions `get`/`setTorque`. This is used as an "external torque" by propagators such as `RigidBodyPropagator`.
  - Default: Zero vector
  - Limitation: Must sum external torques elsewhere then apply to the entity in one place, with the exception of torques included in the propagator code itself.
  - Expressed In: Resident Frame, N * m
- `Dynamics`/`Impulses` (`map, doubleV3`)
  - A set of impulses that can be produced from anywhere in the sim and are consumed by a propagator such as `RigidBodyPropagator`.
  - Each impulse is its own object, and those objects are referenced by the name passed with the `addImpulse()` call. When the impulse is consumed by a `getImpulse()` call, the impulse object under that name in the map is set to zero.
  - Limitation: If the same impulse name is used to add another impulse before the consumer consumes the impulse, the previous impulse value will be lost and not used by the consumer (resulting in missing momentum).
  - Default: Zero vector
  - Expressed In: Resident Frame, N * s

## Graphics
- `Graphics`/`IsLightSource` (`bool`)
  - Only should be true for the main light source entity in the sim. Usually this is the Sun.
  - Default: `false`
- `Graphics`/`Scale` (double)
  - Scale multiplier from original dimensions.
  - Used only by Entity Type `Object` for now (v0.28.0).
  - Default: `1.0`
- `Graphics`/`VisualRadius_m` (`double`)
  - Visual radius of this object in meters.
  - Default: (no value; user-defined behavior)
- `Graphics`/`RenderFar` (`bool`)
  - Not yet implemented. 
  - Far-Render is currently (v0.28.0) turned on by the entity being present as an `EntityRef` in the SimEntity's `CelestialObjects` param map.
- `Graphics`/`FarRender`
  - Param map for Far-Render feature (pixels-wide impostor rendering to show bright objects at extreme distance).
  - `FarRender`/`Radius_m` (`double`)
    - Approximate visual radius which matches disk area to this entity's approximate side profile area.
  - `FarRender`/`AlbedoRGB` (`doubleV3`)
    - Red-Green-Blue Albedo values (fraction of incident light reflected), 0.0->1.0 for 0->100%.
    - Default: `1.0, 1.0, 1.0`

---

# Entity Types

Entities are spawned in different ways depending on their type. Different programs in the Platform handle Entity Types differently. The following describes the significance of each Entity Type as specified in a `Sim Config` or `Entity Template` / `Entity Config`. Besides `FromTemplate` and `Assembly`, these only become significant in our Unreal Engine (UE) client program.

### `Data`
  * Minimal, parameters only.
  * No physical representation in the simulation.
    * Dynamics functions like `getLocation()`, `setVelocity()`, etc are invalid and will cause an error.
  * No `#Data` parameters section.
  * Any unrecognized Entity type will load as a `Data` type.

### `FromTemplate`
  * This type only exists for loading purposes; you will never encounter an actual loaded Entity with type `FromTemplate`; only maybe an `EntityConfig`.
  * The name (`#Required`/`Name`) of this FromTemplate Entity will be used in place of the name on the Entity Template that is loaded.
  * `#FromTemplate` required parameters:
    * `Source_Path`: a `string` with the filepath (relative to the Platform root directory) to an Entity Config to load.
      * _**(TODO): documentation on Entity Template files.**_
    * (Optional) `ParamOverrides`: a param map that you can put parameters in to either overwrite or add onto the loaded template's parameters, including special parameters such as type.

### `Object`
  * Uses a `UStaticMesh` (Unreal Engine static mesh - 3D model with a default material applied) as its physical representation.
  * These static mesh assets are included by SimDynamX into Platform releases.
  * `#Object` required parameters:
    * `Mesh_Path`: a `string` with the results of pasting after doing `Right Click`->`Copy Reference` on a Static Mesh asset in the Content Browser.
  * Uses the `Graphics`/`Scale` parameter to set scale.

### `Object_Loaded`
  * TEMPORARILY DISABLED AS OF 0.8.2-0.14.0+.
    * In 0.14.0 we implemented a Blueprint quick version of this type. A C++ version that reuses this designation is forthcoming.
  * Uses a runtime-loaded 3D model as its physical representation.
  * `#Object_Loaded` required parameters:
    * `Mesh_Path`: a `string` with the filepath relative to the Platform root directory for where to look for this 3D model to load.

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

---

# Entity Member Variables

## On both `Compute_Server` and UE Client:
01. `EntityID_t id`
    * UUID (Universally Unique Identifier)
    * constant per Entity
01. `string name`
    * We do not yet know if we're going to specify this to be unique. At the moment, Entities only need to have a unique name in the Sim Config (for EntityRef assignment purposes). Internal developer discussion here: https://github.com/SimDynamX/SC_Platform/issues/660.
    * constant per Entity
01. `string type`
    * This type affects how this Entity is spawned.
    * constant per Entity

## On `Compute_Server`:
01. Class `Entity` is a subclass of `Entity_Base`.

## On UE Client:
01. Class `EntityComp` is a subclass of both `Entity_Base` and UE class `UComponent`
01. An `EntityComp` is applied to base Entity `AActor`-subclass classes like `AEntity_Impl` and `AEntity_Pawn`.
