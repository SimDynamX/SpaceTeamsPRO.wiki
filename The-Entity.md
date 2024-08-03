| [The Fundamentals](Home#the-fundamentals) → The Entity / Entity Types |
|------------------------------------|

### Up to date for Platform 0.24.1

Written by Connor Jakubik.

---

# The Entity

## What is an Entity?

An `Entity` (class definition in internal SimDynamX repo: [Entity_Base.h](https://github.com/SimDynamX/SC_Platform/blob/master/Compute_Server/server/Entity_Base.h)) is an object in the simulation. An Entity contains Parameters, which define everything there is to know about that Entity. Entities are either defined in the Sim Config or added during the simulation by an `AddEntity` function call.

`Entity` is a subclass of `GenParamMap` (explained in [The Parameter wiki doc](The-Parameter)). The parameters held in an Entity's ParamMap define the entire sim representation of that Entity.

## Entity Member Variables

### On both `Compute_Server` and UE Client:
01. `EntityID_t id`
    * UUID (Universally Unique Identifier)
    * constant per Entity
01. `string name`
    * We do not yet know if we're going to specify this to be unique. At the moment, Entities only need to have a unique name in the Sim Config (for EntityRef assignment purposes). Discussion here: https://github.com/SimDynamX/SC_Platform/issues/660.
    * constant per Entity
01. `string type`
    * This type affects how this Entity is spawned.
    * constant per Entity

### On `Compute_Server`:
01. Class `Entity` is a subclass of `Entity_Base`.

### On UE Client:
01. Class `EntityComp` is a subclass of both `Entity_Base` and UE class `UComponent`
01. An `EntityComp` is applied to base Entity `AActor`-subclass classes like `AEntity_Impl` and `AEntity_Pawn`.

## Entity Common Parameters
`#Required`/`Name`

# Entity Types

Entities are spawned in different ways depending on their type. Different nodes (client & server programs) in the Platform handle Entity Types differently. The following describes the significance of each Entity Type as specified in a `Sim Config` or `Entity Template` / `Entity Config`. Besides `FromTemplate` and `Assembly`, these only become significant in our Unreal Engine (UE) client program.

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
    * `GraphicsFrame`: an EntityRef to the Entity which this Pawn uses the body-fixed frame of as a Graphics Frame. More details in [reference frames docs](ReferenceFrames).

### `Assembly`
  * This (WIP) type is similar to a `FromTemplate` type, except this `Assembly`-type Entity will be kept during the simulation.
  * Upon spawning its subparts, this Assembly will hold `EntityRef` parameters to them in each of the `#Assembly`/`Subparts`/`<subpart name>`/`Ref` locations.
  * `#Assembly` required parameters:
    * `Subparts`: a param map with a nested param map for each Subpart of this Assembly
    * Required parameters for each Subpart:
        * `Source_Path`: a `string` with the filepath (relative to the Platform root directory) to this Entity Template to load.
        * (Optional) `ParamOverrides`: a param map that you can put parameters in to either overwrite or add onto the loaded template's parameters, including special parameters such as type.
        * `Rel_Location`: a `doubleV3` with the location of this subpart relative to its parent.
        * `Rel_Rotation`: a `doubleV4` with the quaternion rotation of this subpart relative to its parent.
        * `Socket`: an `int32` that denotes which of the parent's sockets the subpart occupies, and is -1 if the subpart does not occupy a socket.
        * `Attachment`: a `string` that matches one of a set of possible ways this subpart is attached to its parent: (TODO).

We may add more Entity types in the future. The variable type for the `type` field is a string, so unrecognized types on a certain client can still be parsed correctly.