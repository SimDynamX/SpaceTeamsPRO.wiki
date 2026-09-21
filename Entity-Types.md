| [The Fundamentals](Home#the-fundamentals) → Entity Types |
|------------------------------------|

### Up to date for Platform 0.40.1

Written by Connor Jakubik.

> Prerequisites:
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/Sim-Structure
> - https://github.com/SimDynamX/SpaceTeamsPro/wiki/The-Parameter

---

# Entity Types

Entities are spawned in different ways depending on their type. Different programs in the Platform handle Entity Types differently. The following describes the significance of each Entity Type as specified in a `Sim Config` or `Entity Template` / `Entity Config`. Besides `FromTemplate` and `Assembly`-related types, these only become significant in our Unreal Engine (UE) client program.

### `Data`
  * Minimal, parameters only.
  * No graphical representation in the simulation.
    * Still valid to do Frames or physics things with this entity.
  * No `#Data` parameters section.
  * Any unrecognized Entity type will load as a `Data` type.

### `FromTemplate`
  * This type only exists for loading purposes
    * Inside a simulation, you will not encounter an actual `Entity` with type `FromTemplate`; only `EntityConfig` objects have this type.
  * The name (`#Required`/`Name`) of this FromTemplate Entity will be used in place of the name on the Entity Config that is loaded.
  * `#FromTemplate` required parameters:
    * `Source_Path`: a `string` with the filepath (relative to the Platform root directory) to an Entity Config to load.
      * See [Entity Config Documentation](The-Entity-Config).
    * (Optional) `ParamOverrides`: a param map that you can put parameters in to either overwrite or add onto the loaded template's parameters, including special parameters such as type.

### `Object`
  * Uses a `UStaticMesh` (Unreal Engine static mesh - 3D model with a default material applied) as its physical representation.
  * These static mesh assets are included by SimDynamX into STP releases.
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
  * Uses an Unreal Blueprint subclass of `Entity_Impl` (C++ `AEntity_Impl`) (or subclasses thereof) as its physical representation.
  * Type name can also be `UI`, for backwards compatibility
  * `#BP` required parameters:
    * `BP_Path`: a string with the results of pasting after doing `Right Click`->`Copy Reference` on a Blueprint asset in the Content Browser.
      * _**(NOTE): BP_Path requires you to edit this to remove the `Blueprint'` prefix, and replace the end `'` with `_C`.**_

### `Pawn`
  * This entity represents a Role can be "Possessed" by a user in a simulation.
  * Uses an Unreal Blueprint subclass of `Entity_Pawn` (C++ `AEntity_Pawn`) (or subclasses thereof) as its physical representation.
  * `#Pawn` required parameters:
    * `BP_Path`: a string with the results of pasting after doing `Right Click`->`Copy Reference` on a Blueprint asset in the Content Browser.
      * _**(NOTE): BP_Path requires you to edit this to remove the `Blueprint'` prefix, and replace the end `'` with `_C`.**_
    * `Role_Name`: a string, how this Pawn appears on a Role Picker.
    * `Is_Possessed`: a bool, set to `false` initially, that tracks whether any of the clients in a multiuser sim have taken ownership of this pawn.
    * `Username`: a string, set to `"(No User)"` initially, that indicates the username of the client that takes ownership of this pawn.
    * `GraphicsFrame`: an EntityRef to the Entity which this Pawn uses the body-fixed frame of as a Graphics Frame. If you possess (switch control to) this pawn, the Graphics Frame will be changed to match this Entity. More details in [reference frames docs](ReferenceFrames).
  * `#Pawn` optional parameters:
    * `Gadgets`: set of Unreal Widget classes that are loaded into various Tabs (Left, Right, TopLeft, TopRight) while possessing this pawn.

### `Camera`
  * Move this entity into place by setting its location/rotation and resident frame. Capture an image using C++ or Python functions:
    * C++: `st_camera::CaptureImage()` and `st_camera::OnImageReceived()`
    * Python: `st.CaptureImage()` and `st.OnImageReceived()`
  * No `#Camera` parameters section.
  * Camera image capture properties are specified every time a capture is commanded, not saved into camera entity parameters.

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

# Well-Known Entity Configs
These are some Entity Config (.enconf) files that we use often and are included with the core installation of Space Teams PRO.

> WIP


# Well-Known `BP` Entity Classes

### Widget Panel
Place a Gadget as a 2D panel within the simulation, instead of as part of a Pawn's UI.
- `"BP_Path": "/Game/SpaceCRAFT_2_UI/E_WidgetPanel.E_WidgetPanel_C"`
- Example Usage:
    - Everything inside `"Params": {` gets passed to the Gadget's params
    ```json
    {
				"#BP": {
					"BP_Path": "/Game/SpaceCRAFT_2_UI/E_WidgetPanel.E_WidgetPanel_C"
				},
				"#Required": {
					"Name": "Panel3",
					"Systems": [],
					"Type": "BP"
				},
				"Dynamics": {
					"Propagator": "Custom",
					"ResidentFrame": [
						"EntityRef",
						"Orion"
					]
				},
				"Location": [
					"doubleV3",
					1.070949,
					0.231187,
					1.494932
				],
				"Rotation": [
					"doubleV4",
					0,0.2251364,0,0.9743273
				],
				"Gadget": {
					"WidgetClass": "WidgetBlueprint'/Game/SpaceCRAFT_2_UI/InSim/W_CameraDisplay.W_CameraDisplay'",
					"Size_cm": [ "doubleV2", 15.0, 15.0 ],
					"Resolution_pix_cm": 40,
					"CameraFacing": false,
					"Params": {
						"Entity": ["EntityRef", "DockingCamera"],
						"Framerate": 5.0,
						"Properties": {
							"CaptureID": ["uint32", 0],
							"FOV": ["double", 30.0],
							"Cols": ["int32", 512],
							"Rows": ["int32", 512],
							"Physical": false,
							"Exposure": ["double", 14.0],
							"ISO": ["float", 100.0],
							"fStop": ["float", 5.6],
							"minfStop": ["float", 1.2],
							"shutterSpeed_Hz": ["float", 500],
							"numApertureBlades": ["int32", 6],
							"chrom_abbr_intensity": ["float", 0.0],
							"focus_distance_m": ["float", 1000],
							"chrom_abbr_offset": ["float", 0.0]
						},
						"Crosshair": true
					}
				}
			},
    ```


### Widget Panel Example - Camera Display

> WIP

### Widget Panel Example - Text Display

> WIP

### VR-Interactable Entities
- Joysticks (rotational hand controllers), translational hand controllers, throttles, buttons

> WIP