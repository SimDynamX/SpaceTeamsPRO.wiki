| [The Fundamentals](Home#the-fundamentals) → The Sim Config |
|------------------------------------|

### Up to date for Platform 0.10.0.

Written by Connor Jakubik.

# The Sim Config

> TODO for page version update to 0.17.1:
> - IncludeSims
> - J2000Frame
> - GraphicsFrame
> - Dynamics/IsRebaseCenter
> - deprecated Advanced Parameters
> - StartDateTAI
> - EndDateTAI

Feature Tracks: 
- https://github.com/SimDynamX/SC_Platform/issues/379
- https://github.com/SimDynamX/SC_Platform/issues/1222

The Simulation Configuration file, or Sim Config for short, is a [`JSON`-formatted](https://www.json.org/json-en.html) text file that holds a simulation's Entities, Systems, and their initial conditions. This sim config is intended to represent the entirety of the initial state and settings of a simulation. This way, changes to a simulation such as tweaking a coefficient or adding another Entity are localized in one file, and not in compiled code.

The sim config JSON format maps directly to the ParamMap representation of Entity and System parameters that will exist in the simulation.

### An Empty Sim Config

This is an empty Sim Config, with schema version 2.0.0. Sim Configs without a `"meta"` field are assumed to be schema version 1.0.0 (deprecated).

```json
{
    "meta": {
        "schemaversion_major": 2,
        "schemaversion_minor": 0,
        "schemaversion_patch": 0,
        "Title": "Example Empty Sim Config",
        "Description": "",
        "LastEditingProgram": "N/A",
        "LastEditedWhen": "N/A"
    },
    "SystemManager": {
        "Systems": [
        ],
	"Taskflows": [
	]
    },
    "DataManager": {
	"SimEntity": {
		"#Required": {
			"Systems": []
		},
		"Time": {
			"UseCurrentTime": false,
			"Timescale": 1.0,
			"dateYear": [ "int32", 2022 ],
			"dateMonth": [ "int32", 10 ],
			"dateDay": [ "int32", 1 ],
			"dateHour": [ "int32", 0 ],
			"dateMinute": [ "int32", 0 ],
			"dateSecond": [ "double", 0.0 ]
		}
	},
        "entities": [
        ]
    }
}
```

# Systems
The "behavior" of a simulation will always be handled by Systems, but the Sim Config is where the user specifies which Systems are needed and how each System instance is configured. The Systems are not currently being read by the UE4 client, but may be in the future for reference purposes. System code only runs in the Server.

### Example: SystemManager portion of a simulation

```json
{
	"SystemManager": {
		"Systems": [
			{
				"Nametag": "SDCC_Setup",
				"Active": true,
				"Source": "SDCC_2020/bin/SDCC_Setup",
				"Type": "TaskflowTask",
				"Frequency": 1.0,
				"Inst_Parameters": {
					"timescale": 1.0
				}
			},
			{
				"Nametag": "ISS_Trajectory",
				"Active": true,
				"Source": "ISS_Orbit/bin/Satellite",
				"Type": "TaskflowTask",
				"Frequency": 100.0,
				"Inst_Parameters": {
					"timescale": 1.0,
					"UseRealTelemetry": false,
					"UseExistingLocation": true
				}
			},
			{
				"Nametag": "Point_NegZ_At_Earth",
				"Active": true,
				"Source": "PointAt/bin/PointAt",
				"Type": "TaskflowTask",
				"Frequency": 200.0,
				"Inst_Parameters": {
					"PointedAtName": "Earth",
					"AxisToPointWith": "-z",
					"UseSecondConstraint": true,
					"SecondConstraintMode": "VelocityDirection",
					"SecondConstraintAxis": "x"
				}
			},
			{
				"Nametag": "Data_Monitor",
				"Active": true,
				"Source": "Data_Monitor/bin/Data_Monitor_3",
				"Type": "Data",
				"Frequency": 15.0,
				"Inst_Parameters": {
				}
			},
			{
				"Nametag": "Spicy",
				"Source": "Spicy/bin/Spicy",
				"Type": "TaskflowTask",
				"Frequency": 100.0,
				"Inst_Parameters": {
					"timescale": 1.0,
					"UseCurrentTime": true
				}
			}
		],
		"Taskflows": [
			{
				"Nametag": "OrbitalMotion",
				"Active": true,
				"Type": "DependencyGraph",
				"Frequency": 100.0,
				"Systems": [
					"SDCC_Setup",
					"Spicy",
					"ISS_Trajectory"
				],
				"Dependencies": [
					["SDCC_Setup","before","Spicy"],
					["Spicy","before","ISS_Trajectory"]
				]
			}
		]
	},
```

* The `"Nametag"` field should be used for giving the System a short but identifiable name, which is then used for assigning that System instance to Entities. For example, if I was using the Data_Monitor_2 System, I may make the Nametag just "Data_Monitor". This allows the user to change out the Source of a System while keeping the same Nametag on the assigned Entities.
* The `"Source"` field is for the path to the compiled binary of a System. The path is relative from inside the `Compute_Server/packages/` directory. This binary file is a Dynamically Loaded Library (.dll) AKA Shared Object (.so), which is made when the System is compiled. SpaceCRAFT tries to load the DLL, and reports to the console output if the loading fails.
* The `"Type"` field is used to specify how a System is set up, and if it is a special variant of System.
  * Types:
    * `"Normal"` - `C++`-code System that compiled along with the SpaceCRAFT build; normal.
    * `"Internal"` - `C++`-code System that is normal except for having extended access to core SpaceCRAFT code. These libraries require full SpaceCRAFT Compute_Server source code access to compile/recompile. Use this type only if you know what you are doing; the access you get violates core SpaceCRAFT architecture principles in order to provide what amount to "admin tools".
      * Subclass of `Internal_System`
    * `"Lua"` - `lua`-script System that starts an interpreter that executes a given `.lua` script at "Source", with access to the SpaceCRAFT Lua API.
      * You don't make another C++ file for this; just the `.lua` script in a `/src` directory.
    * `"Python"` - python-script System that starts another process that executes a given `.py` script at "Source", with access to the SC_Compute_Server Python API.
    * `"TaskflowTask"` - A Normal System which has its normal update cycle replaced by special update ordering in a Taskflow with other Systems. This is most often arranged in a `"DependencyGraph"` Taskflow, where dependencies between Systems are specified and all Systems run as asynchronously as possible with the exception of the dependencies.
* The `"Frequency"` field is for specifying a target update rate (in Hz) for the System to attempt to hit. This is how often the update() function will be called in your System. Warnings will appear if your System spends too long in the update() to fit within the allotted period.
* The `"Active"` field specifies if the System init and update functions run. 
  * If `"Active": true` or `"Active"` is not specified, the System will run its init functions right away on sim startup, and then continue to update.
  * If `"Active": false`, the System will not start immediately. If something ends up activating the System later, it will init if it hasn't already, then it will proceed to update.
  * If a System is set inactive by something later on, no further updates will run on that System until it is reactivated.
* The `"Inst_Parameters"` are very similar to Entity parameters. These are accessible through `GetInstParam<type>(string key)` inside the System, and use the Generic Parameter interface. These should be used as a means of configuring a System with state values like Timescale, current date/time, etc. Anything you can do with Entity parameters, you can do with System Instance parameters too, including nesting and EntityRef parameters.

# Entities
Unless you do some odd stuff in Unreal Engine, all of the objects in your simulation will be Entities, spawned from the specifications given by each Entity declaration in the Sim Config. Each Entity gets parsed by both the Server and Unreal, but they do very different things with the data.

### Example: DataManager portion of Big_V2.json (Schema version 2.0.0)

```json
{
    "DataManager": {
        "SimEntity": 
        {
            "#Required": {
                "Type": "Data",
                "Systems": []
            },
            "Time": {
                "UseCurrentTime": true,
                "Timescale": 1.0,
                "dateYear": ["int32", 2017],
				"dateMon": ["int32", 8],
				"dateDay": ["int32", 21],
				"dateHour": ["int32", 18],
				"dateMin": ["int32", 26],
				"dateSec": ["double", 40.0]
            }
        },
        "entities": [
          {
            "#Required": {
              "Name": "BigEntity",
              "Type": "Object_Loaded",
              "Systems": []
            },
            "#Object_Loaded": {
              "Mesh_Path": "Some/Path/To/Mesh"
            },
            "Dynamics": {
              "PropagationType": "ComputePosition",
              "InterpolationType": "Interp1stOrder",
              "ControlledObject": true,
              "GenerateCollider": true,
              "Mass": 200.4
            },
            "Graphics": {
              "Scale": 2.0,
              "IsLightSource": true,
              "RenderFar": true
            },

            "BP_Path": "Some/Path/To/BP",
            "double_down": 10,
            "floating_high": [ "float", 88.6 ],
            "is_cool": [ "bool", true ],
            "name": "Big Cool Guy",
            "age": [ "int32", 55 ],
            "two_times": [ "doubleV2", 2, 3 ],
            "three_times": [ "doubleV3", 4, 5, 6 ],
            "four_times": [ "doubleV4", 7, 8, 9, 10 ],
            "mat_2": [
              "doubleM2x2",
              11,
              12,
              21,
              22
            ],
            "mat_3": [
              "doubleM3x3",
              11,
              12,
              13,
              21,
              22,
              23,
              31,
              32,
              33
            ],
            "mat_4": [
              "doubleM4x4",
              11,
              12,
              13,
              14,
              21,
              22,
              23,
              24,
              31,
              32,
              33,
              34,
              41,
              42,
              43,
              44
            ],
            "mat_5": [
              "doubleM5x5",
              11,
              12,
              13,
              14,
              15,
              21,
              22,
              23,
              24,
              25,
              31,
              32,
              33,
              34,
              35,
              41,
              42,
              43,
              44,
              45,
              51,
              52,
              53,
              54,
              55
            ],
            "mat_6": [
              "doubleM6x6",
              11,
              12,
              13,
              14,
              15,
              16,
              21,
              22,
              23,
              24,
              25,
              26,
              31,
              32,
              33,
              34,
              35,
              36,
              41,
              42,
              43,
              44,
              45,
              46,
              51,
              52,
              53,
              54,
              55,
              56,
              61,
              62,
              63,
              64,
              65,
              66
            ],
            "little": [ "EntityRef", "LittleEntity" ],
            "dub_arr": [ "array", "double", 0.0, 1.1, 2.2, 3.3, 4.4, 5.5 ],
            "bool_arr": [ "array", "bool", true, true, false, false ],
            "int_arr": [ "array", "int32", 0, 1, 2, 3, 4, 5 ],
            "v_arr": [
              "array",
              "doubleV2",
              [ 0.0, 0.1 ],
              [ 1.0, 1.1 ],
              [ 2.0, 2.1 ],
              [ 3.0, 3.1 ],
              [ 4.0, 4.1 ]
            ],
            "empty_dub_arr": [ "array", "double" ],
            "str_arr": [ "array", "string", "0", "1", "2" ],
            "advanced_parameter_JSON": [
              {
                "Type": "string",
                "NotType": "JSON",
                "Value": "yo",
                "NotValue": {
                  "JSONstuff": "JSONvaluestuff",
                  "_": "Any valid JSON is fine here"
                },
                "Description": ""
              }
            ],
            "advanced_parameter_array": [
              {
                "Type": "array",
                "Value": [ "double", 0.1, 0.2 ]
              }
            ],
            "advanced_parameter_units": [
              {
                "Type": "double",
                "Value": 0.1,
                "Unit": "lumen"
              }
            ],
            "advanced_parameter_specifiers": [
              {
                "Type": "double",
                "Value": 0.1,
                "Unit": "lumen",
                "Description": "Test advanced parameter with more advanced stuff",
                "Const": true,
                "RateLimitRate": 100.0
              }
            ],
            "advanced_parameter_specifiers2": [
              {
                "Type": "string",
                "Value": "hello",
                "Unit": "",
                "Description": "Test advanced parameter with more advanced stuff",
                "Const": false
              }
            ],
            "SensorArmOffset": [
              {
                "Type": "doubleV3",
                "Value": [ 0.0, 0.1, 0.3 ],
                "Unit": "meter",
                "Description": "Example usage of advanced parameter"
              }
            ],
            "NestedParamMap1": {
              "double_down": 10,
              "floating_high": [ "float", 88.6 ],
              "is_cool": [ "bool", true ],
              "name": "Big Cool Guy",
              "SensorArmOffset": [
                {
                  "Type": "doubleV3",
                  "Value": [ 0.0, 0.1, 0.3 ],
                  "Unit": "meter",
                  "Description": "Example usage of advanced parameter"
                }
              ]
            },
            "SCTimestamp": [ "timestamp", "1973-09-16T06:03:52.000Z" ],
            "SCDuration": [ "duration", 0.123, "s" ],
            "SCDurationMin": [ "duration", 0.123, "m" ],
            "SCDurationDays": [ "duration", 3.14, "d" ],
            "SCDurationKyears": [ "duration", 20.71, "kyear" ],
            "SCTimestampArr": [ "array", "timestamp", "1973-09-16T06:03:52.000Z", "1776-07-4T12:43:52.000Z", "1876-10-4T00:03:52.000Z" ],
            "SCDurationArr": [ "array", "duration", 1.0, -0.83, "sec" ],
            "SCDurationArrDays": [ "array", "duration", 8.5, -9.9, "days" ],
            "test_int8": [ "int8", 0 ],
            "test_int16": [ "int16", 0 ],
            "test_int32": [ "int32", 0 ],
            "test_int64": [ "int64", 0 ],
            "test_uint8": [ "uint8", 0 ],
            "test_uint16": [ "uint16", 0 ],
            "test_uint32": [ "uint32", 0 ],
            "test_uint64": [ "uint64", 0 ],
            "Empty_Array": [ "array", "double" ],
            "Empty_Map": {}
          },
            {
                "#Required": {
                    "Name": "LittleEntity",
                    "Type": "Object",
                    "Systems": []
                },
                "#Object": {
                    "Mesh_Path": "Some/Path/To/Mesh"
                },
                "some_other_param": 42.0
            }
        ]
    }
}
```

* "Name": Identifier for an Entity.
* "Systems": JSON Array of Nametags of Systems to apply to this Entity.

The Directional Light in UE4 is handled by finding the first (last?) Entity with the parameter "IsSimLightSource": true, then using that Entity's location compared to the UE4 origin for the light direction. If no entity is found with that parameter true, the light direction does not change.

### Schema 2.0.0 Entity sim config structure
```json
"entities": [
```
* In the "entities" section
```json
            {
                "#Required": {
                    "Name": "BigEntity",
                    "Type": "Object_Loaded",
                    "Systems": ["ExampleSystem1", "ExampleSystem1"]
                },
                "#Object_Loaded": {
                    "Mesh_Path": "Some/Path/To/Mesh"
                },
```
* The `{` starts the Entity. 
* The `"#Required"` section is always required, no matter the type. 
* `"Name"` is used as the name for this Entity for labeling and EntityRef purposes. 
* `"Type"` affects how this Entity is spawned in the UE4 client. 
* `"Systems"` is a JSON array of System nametags for the Systems that apply to this Entity.

Most of the time, there will be another required section that is dependent on `Type`. It will be named the same as the value of Type. Information on Entity Types here: https://github.tamu.edu/SpaceCRAFT/Platform/wiki/The-Entity#entity-types

```json
                "Dynamics": {
                    "PropagationType": "ComputePosition",
                    "InterpolationType": "Interp1stOrder",
                    "ControlledObject": true,
                    "GenerateCollider": true,
                    "Mass":  200.4
                },
                "Graphics": {
                    "Scale": 2.0,
                    "IsLightSource": true,
                    "RenderFar": true
                },

                "BP_Path": "Some/Path/To/BP",
                "double_down": 10,
                "floating_high": ["float", 88.6],
                "Location": ["doubleV3", 0.0, 0.0, 0.0],
                "Rotation": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
                "Velocity": ["doubleV3", 0.0, 0.0, 0.0],
                "AngVelocity": ["doubleV3", 0.0, 0.0, 0.0],
                ...
```
* These are some more common parameters. All of the parameters outside of the `#Required` and `#<Type name>` sections, Entities don't absolutely require more parameters to be spawned; default values will be assumed. 
* Of course, you will probably need certain parameters on your Entities so they can be used with your Systems. You have the option of using Nested Parameter Maps, or just dumping the parameter into the top-level list with all the others.
  * Dump with the rest: Just add the parameter anywhere outside of the `#Required` and `#<Type name>` sections.
  * Nested Parameter Maps: example:
  ```json
  "_": "(Inside an Entity in entities)",
  "NestedMap1": {
      "NestedMap2": {
          "NestedMap3": {
              "NestedMap4": {
                  "NestedMap5": {
                      "ParameterKey1": "ParameterValue1"
                  }
              },
              "ParameterKey1": "All of these nested maps are valid places for more parameters",
              "ParameterKey2": "You only need to follow JSON's rules on no duplicate keys; you can use the same key in a different map.",
              "RandomName_jlkejoasjdflsflkw": 1.1
          }
      }
  }
  ```
  * Here's how you would get the value 
  ```c++
  string this_got_ParameterValue1 = anEntity->GetParam<string>({""NestedMap1","NestedMap2","NestedMap3","NestedMap4","NestedMap5","ParameterKey1"});
  ```

### Schema 2.0.0 SimEntity

The SimEntity is a globally accessible Entity, made specifically to contain simulation-wide configuration settings like Time.

```json
"SimEntity": {
```
In the `SimEntity` object on `DataManager`...
```json
		"#Required": {
			"Systems": []
		},
```
We have the same required parameters as any other entity, except no Name or Type is needed.

The SimEntity can have Systems applied to it too.

The SimEntity will always be of type `Data`. `Data` entities still exist in the client application but don't have any spatial/visual significance. They're just data containers.
```json
		"Time": {
			"UseCurrentTime": false,
			"Timescale": 1.0,
			"dateYear": [ "int32", 2022 ],
			"dateMonth": [ "int32", 10 ],
			"dateDay": [ "int32", 1 ],
			"dateHour": [ "int32", 0 ],
			"dateMinute": [ "int32", 0 ],
			"dateSecond": [ "double", 0.0 ]
		}
```
The Time structure here consists of an option to use the current real-life time, a number for timescale (can be negative), and a date-time structure for use if `"UseCurrentTime": false`. This time right here is 2022 October 1st, 00:00:00. Leap seconds are handled by going to 23:59:60 on the clock instead of 00:00:00. This is in the TAI time standard, which you can use various online conversion tools to convert UTC or other timezones into.
```json
	},
```
End of the SimEntity.

---

### Schema 1.0.0 Entity sim config structure
Schema 1.0.0 is MUCH less structured, and attempts at authoritatively defining it have come up short. We may never update this document for backwards compatible info as Schema 1.0.0 is deprecated in Platform Version 0.8.2. In short, mostly the same parameter names are used, except nesting is ignored; all the parameters end up at the top of the hierarchy anyway.

<details>
  <summary>Example: DataManager portion of a simulation (1.0.0 Schema)</summary>

  (Untested/unverified)
  ```json
        "DataManager": {
		"entities": [
			{
				"Name": "Orbit1",
				"Type": "Pawn",
				"Systems": ["Data_Monitor"],
				"BP_Path": "/Game/SpaceCraft_UI/FlatScreen/UIP2D_Orbit.UIP2D_Orbit_C",
				"Scale": 1,
				"Mass": 1,
				"PropagationType": "NoPropagation",
				"RenderFar": true,
				"Parameters": {
					"ControlledObject": false,
					"Velocity": ["doubleV3", 0.0, 0.0, 0.0],
					"AngVelocity": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Location": ["doubleV3", 0.0, 0.0, 0.0],
					"Rotation": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"AttachedToEntity": ["EntityRef", "Orbit_Normal_Body"]
				}
			},
			{
				"Name": "Orbit_Normal_Body",
				"Type": "BP",
				"Systems": [ "SDCC_Setup", "ISS_Trajectory", "Data_Monitor",  "Point_NegZ_At_Earth"],
				"Loadable_Mesh": false,
				"Generate_Collider": false,
				"Mesh_Path": "StaticMesh'/Engine/BasicShapes/Cube.Cube'",
				"BP_Path": "/Game/StaticMeshes/Vehicles/ISS/ISS_Full_Animated.ISS_Full_Animated_C",
				"InterpolationType2": "NoInterpolation",
				"InterpolationType": "Interp1stOrder",
				"Scale": 1,
				"Mass": 1,
				"RenderFar": true,
				"Parameters": {
					"ControlledObject": true,
					"Location": ["doubleV3", 0.0, 0.0, 0.0],
					"Velocity": ["doubleV3", 0.0, 0.0, 0.0],
					"AngVelocity": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Rotation": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Counter": ["int32", 0],
					"OverrideGravParameter": 398600.4418,
					"Altitude_km": 0.0,
					"TELEM_psarj": "NO_DATA",
					"TELEM_ssarj": "NO_DATA",
					"TELEM_ptrrj": "NO_DATA",
					"TELEM_strrj": "NO_DATA",
					"TELEM_beta1a": "NO_DATA",
					"TELEM_beta1b": "NO_DATA",
					"TELEM_beta2a": "NO_DATA",
					"TELEM_beta2b": "NO_DATA",
					"TELEM_beta3a": "NO_DATA",
					"TELEM_beta3b": "NO_DATA",
					"TELEM_beta4a": "NO_DATA",
					"TELEM_beta4b": "NO_DATA"
				}
			},
			{
				"Name": "Sun",
				"Type": "Object",
				"Systems": ["Spicy", "Data_Monitor", "SDCC_Setup"],
				"Loadable_Mesh": false,
				"Generate_Collider": false,
				"Mesh_Path": "StaticMesh'/Game/Solar_System/Sun/Solar_System_Models_Sun.Solar_System_Models_Sun'",
				"Scale": 1000000.0,
				"Mass": 1989000000000000000000000000000.0,
				"RenderFar": true,
				"Parameters": {
					"ControlledObject": false,
					"State": "Free",
					"IsLightSource": true,
					"Location": ["doubleV3", 0.0, 0.0, 0.0],
					"Velocity": ["doubleV3", 0.0, 0.0, 0.0],
					"AngVelocity": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Rotation": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"observerframe": "J2000",
					"correction": "NONE",
					"observer": "EARTH",
					"time": 0.0,
					"body": "SUN",
					"bodyframe": "IAU_SUN"
				}
			},
			{
				"Name": "Earth",
				"Type": "BP",
				"Systems": ["Spicy", "Data_Monitor","Point_NegZ_At_Earth", "SDCC_Setup"],
				"Loadable_Mesh": false,
				"Generate_Collider": false,
				"Mesh_Path": "StaticMesh'/Game/Solar_System/Earth/Solar_System_Models_Earth.Solar_System_Models_Earth'",
				"BP_Path": "/Game/Solar_System/Earth/Octants8k/OctantEarthBP.OctantEarthBP_C",
				"Scale": 1.0,
				"Mass": 5972200000000000000000000.0,
				"RenderFar": true,
				"Parameters": {
					"ControlledObject": false,
					"State": "Free",
					"AngVelocity": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Location": ["doubleV3", 0.0, 0.0, 0.0],
					"Velocity": ["doubleV3", 0.0, 0.0, 0.0],
					"Rotation": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"observerframe": "J2000",
					"correction": "NONE",
					"observer": "EARTH",
					"time": 0.0,
					"body": "EARTH",
					"bodyframe": "IAU_EARTH",
					"AtmosphereType": "Dome"
				}
			},
			{
				"Name": "Moon",
				"Type": "BP",
				"Systems": ["Spicy", "Data_Monitor","SDCC_Setup"],
				"Loadable_Mesh": false,
				"Generate_Collider": false,
				"Mesh_Path": "StaticMesh'/Game/Solar_System/Moon/Solar_System_Models_Moon.Solar_System_Models_Moon'",
				"BP_Path": "/Game/Solar_System/Moon/Octants8k/OctantMoonBP.OctantMoonBP_C",
				"Scale": 1.0,
				"Mass": 73476730900000000000000.0,
				"RenderFar": true,
				"Parameters": {
					"ControlledObject": false,
					"State": "Free",
					"AngVelocity": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Rotation": ["doubleV4", 0.0, 0.0, 0.0, 1.0],
					"Location": ["doubleV3", 0.0, 0.0, 0.0],
					"Velocity": ["doubleV3", 0.0, 0.0, 0.0],
					"observerframe": "J2000",
					"correction": "NONE",
					"observer": "EARTH",
					"time": 0.0,
					"body": "MOON",
					"bodyframe": "IAU_MOON"
				}
			}
		]
	}
  }
  ```

</details>

---

# Parameters
Each Entity has its own list of Parameters and their initial values. They are a key-value pair with a string for the key and one of a few formats for the value. 
```json
{
"key": "value of some sort",
"this_is_parsed_as_double": 10,
"this2_is_parsed_as_double": 10.0,
"this3_is_parsed_as_double": 10.0e6,
"this_is_parsed_as_string": "hello",
"this_is_parsed_as_bool": true,
"this_is_parsed_as_integer": ["int32", 55],
"this_is_parsed_as_EntityRef": ["EntityRef", "NameOfOtherEntityInThisSimConfig"]
}
```

These values given in the Sim Config determine what Parameter Type the Parameter is. If an integer or floating point number is used, that parses as a Double. If a Boolean is used, that parses as bool. If a string is used, that parses as a string. Finally, if an array (`[......]`) is used, it parses differently. The way we have coded our JSON decoder means that the Array type is how we define the rest of the possible types. The first index of that array holds a string with the value type like doubleV3 (3-vector of double). The remaining indices are used for the initial value(s) of that type.