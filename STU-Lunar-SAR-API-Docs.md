### Up to date for Platform 0.27.1 and STU Lunar SAR 1.0.0

Written by Neil McHenry

> Prerequisites:
> - [STU Lunar SAR Competitor Setup & Learning](STU-Lunar-SAR-Competitor-Setup-&-Learning)

> TODO:
> - Final updates for Task 1

---

Link back to STU 2024 Lunar SAR Rules & Info: https://github.com/SimDynamX/SpaceTeamsPro/discussions/33

# Available Mission Manager Functions

This document lists the commands available for use in the mission manager script. Each command is designed to control specific actions of an entity within the simulation environment.

## Movement Commands

* **`MoveToCoord`**
    * Moves an entity to a specified XY coordinate.
    * Parameters:
        * `en`: The entity to be moved (e.g., LTV1).
        * `xy`: An `XY` object representing the target coordinate.
        * `task_id`: A unique string identifier for this move command.
    * Example Usage:
        ```python
        # Create an XY coordinate object
        target_xy = XY(100.0, 50.0) 
        
        # Create a MoveToCoord command for LTV1 with task ID "Move1"
        move_command = Command_MoveToCoord(LTV1, target_xy, "Move1") 
        ```

## Orientation Commands

* **`RotateToAzimuth`**
    * Rotates an entity to a specified azimuth angle.
    * Parameters:
        * `en`: The entity to be rotated.
        * `azimuth`: The target azimuth angle in degrees.
        * `task_id`: A unique string identifier for this rotate command.
    * Example Usage:
        ```python
        # Create a RotateToAzimuth command for LTV2 to face 90 degrees with task ID "Rotate1"
        rotate_command = Command_RotateToAzimuth(LTV2, 90.0, "Rotate1") 
        ```

## Camera Commands (Not available in *Platform 0.27.1 or 0.27.2 and STU Lunar SAR 1.0.0*, will be enabled for Activity 2)

* **`CameraPan`**
    * Controls the pan of a camera attached to an entity.
    * Parameters:
        * `en`: The entity whose camera will be panned.
        * `azimuth_deg`: The target azimuth angle in degrees.
        * `elevation_deg`: The target elevation angle in degrees.
        * `task_id`: A unique string identifier for this camera pan command.
    * Example Usage:
        ```python
        # Create a CameraPan command for LTV1 with task ID "CameraPan1"
        camera_command = Command_CameraPan(LTV1, 45.0, 30.0, "CameraPan1") 
        ```
* **`CaptureImage`**
    * Captures an image using a camera attached to an entity.
    * Parameters:
        * `en`: The entity whose camera will capture the image.
        * `exposure`: The exposure value for the image capture.
        * `task_id`: A unique string identifier for this image capture command.
    * Example Usage:
        ```python
        # Create a CaptureImage command for LTV2 with task ID "Capture1"
        capture_command = Command_CaptureImage(LTV2, 4.0, "Capture1") 
        ```


## Entity Telemetry

The `EntityTelemetry` module provides functions to access telemetry data for entities in the simulation. This data includes position, orientation, sensor readings, and communication status.

**Example Usage:**

```python
import API.EntityTelemetry as ET

# Get the current XY position of LTV1
current_xy, has_comms = ET.GetCurrentXY(LTV1)

# Get lidar obstacle data from LTV1
rel_vecs, radii, had_comms = ET.GetLidarObstacles(LTV1)
st.logger_info("Lidar info: " + str(rel_vecs) + ", " + str(radii) + ", " + str(had_comms))
```



## Entity Telemetry Functions

* **`HasComms(en)`**
    * Checks if an entity has communication capabilities.
    * Returns: `True` if the entity has comms, `False` otherwise.

* **`GetMovementState(en)`**
    * Retrieves the movement state of an entity.
    * Returns: A tuple containing the movement state (e.g., "Moving", "Stopped") and a boolean indicating comms status.

* **`IsMoving(en)`**
    * Checks if an entity is currently in motion.
    * Returns: A tuple containing a boolean indicating if the entity is moving and another boolean for comms status.

* **`GetCurrentXY(en)`**
    * Gets the current XY coordinates of an entity.
    * Returns: A tuple containing an `XY` object representing the coordinates and a boolean for comms status.

* **`GetMoveToXY(en)`**
    * Gets the target XY coordinates to which an entity is moving.
    * Returns: A tuple containing an `XY` object representing the target coordinates and a boolean for comms status.

* **`GetAzimuth(en)`**
    * Gets the current azimuth angle of an entity.
    * Returns: A tuple containing the azimuth angle in degrees and a boolean for comms status.

* **`GetLidarObstacles(en)`**
    * Retrieves lidar sensor data about obstacles around an entity.
    * Returns: A tuple containing a list of relative vectors to obstacles, a list of their radii, and a boolean for comms status.

* **`GetTargetScanStatus(en)`**
    * Checks if the target has been detected by the scanner.
    * Returns: A tuple containing a boolean indicating target detection, the target's location as a NumPy array, and a boolean for comms status.

## Task Graph

The `TaskGraph` module provides a way to define and manage a sequence of tasks with dependencies. Each task represents an action to be performed by an entity, such as moving to a location or capturing an image. The task graph ensures that tasks are executed in the correct order and that dependencies between tasks are met.

**Example Usage:**

```python
import TaskGraph as TG

# Create a task graph
task_graph = TG.TaskGraph()

# Define tasks
task1 = TG.Task("Task1", Command_MoveToCoord(LTV1, XY(10, 20), "Task1"))
task2 = TG.Task("Task2", Command_RotateToAzimuth(LTV1, 90, "Task2"))

# Add tasks to the graph with dependencies
task_graph.add_task(task1, [])  # No dependencies for the first task
task_graph.add_task(task2, ["Task1"])  # task2 depends on task1

# ... (rest of the script)