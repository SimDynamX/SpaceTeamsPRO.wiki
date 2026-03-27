### Up to date for Platform 0.46.2

Written by JC Luna.

---

# Curve Drawing
Space Teams PRO provides a simple programming interface for drawing custom curves within the graphical client.
Curves exist in the simulation as entities
and share the location and orientation of the entity that represents their origin.
This means that you can represent an orbit defined in the Earth Centered Inertial frame
by placing the curve entity at origin of the Earth Centered Inertial entity found in many Solar System simulations, for example.

## Contents
- [Curve Parameters](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#curve-parameters)
- [C++](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#c)
    - [At a Glance](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#at-a-glance)
    - [Detailed Explanation](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#detailed-explanation)
    - [Example](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#example)
- [Python](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#Python)
    - [At a Glance](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#at-a-glance-1)
    - [Detailed Explanation](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#detailed-explanation-1)
    - [Example](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#example-1)
- [Result of Examples](https://github.com/SimDynamX/SpaceTeamsPRO/wiki/Curve-Drawing#result-of-examples)

## Curve Parameters
Note that the specific names vary by implementation language.
- AutoUpdates
    - Boolean
    - Whether or not the curve automatically redraws itself.
    - Defaults to true.
- Closed
    - Boolean
    - Whether or not the curve closes in on itself. When true, the first and last points are connected in a curve
    - Defaults to false.
- Color
    - DoubleV4
    - The color of the curve, in normalized RGBA space.
    - Defaults to opaque red: `(1, 0, 0, 1)`.
- OriginEntity
    - EntityRef
    - The entity that represents the curve's origin.
- Points
    - Array of DoubleV3
    - The points to plot, in kilometers.
- RequiresUpdate
    - Boolean
    - Whether or not the curve should redraw itself.
    This is always true for a curve that automatically updates itself.

## C++
### At a Glance
- Header File: `Visualization/CurveDrawing.h`
- Namespace: `spaceteams::vis::curves`
    - Key Members of This Namespace
        - `params::CurveInitParams`
        - `DrawCurve()`
        - `SetPoints()`
        - `GetPoints()`

### Detailed Explanation
Inclusion of `Visualization/CurveDrawing.h` is the minimum amount of work required to use curves.
With this,
there are several options for curve drawing through the multiple overloads of `DrawCurve()` which use:
1. `params::CurveInitParams` struct usage
2. A `spaceteams::SimGlobals::AddEntityFromConfig()`-like interface
3. Verbose positional arguments

Since the curve created through these methods is an entity,
it is possible to update its appearance after initialization using the `SetParam()` function.
The param keys to use are located under `spaceteams::vis::curves::params`.
For the common action of setting and getting points from a curve,
`SetPoints()` and `GetPoints()` functions exist under the curves namespace.
Points are measured in kilometers.

### Example
Consider the example of an orbit with points expressed
in the non-inertial Earth-centered, Earth-fixed frame.
You can represent this using the curve drawing interface.

The example assumes that the following exists in code:
```cpp
#include "Visualization/CurveDrawing.h"
using namespace spaceteams::vis::curves;
```

These exist alongside the following declarations.
Details on both how points for the orbit
and the reference to the Earth are acquired
are withheld:
```cpp
std::vector<SC_DoubleV3> points; // in km
SC_EntityRef earth;
```

Finally, a call to `DrawCurve()`.
This uses the preferrable first method.
```cpp
params::CurveInitParams initParams;
initParams.OriginEntity = earth;
initParams.Points = points;
initParams.Closed = true;
initParams.Color = SC_DoubleV4(0.0, 0.0, 1.0, 1.0);

SC_EntityRef curve = DrawCurve(initParams);
```

Calls to `SetPoints()` offer another way of setting the points visualized,
Initialization with points is offered for convenience.

## Python
### At a Glance
- Module: `spaceteams.vis.curves`
- Key Members of This Module:
    - `DrawCurve()`
    - `SetPoints()`
    - `GetPoints()`

### Detailed Explanation
Python conveniently allows for passage of named arguments, with no set order, through keyword arguments.
A call to `DrawCurve()` still returns an entity representing the curves,
and the regular routines of getting and setting points still exist.

### Example
Consider an orbit about the Earth in a non-inertial Earth-centered, Earth-fixed frame.
These code snippets,
working off of the Python system template,
demonstrate how to achieve this result.

First, consider that these declarations contain references to the Earth
and the points of some craft about it, expressed in the same non-inertial basis as above.
Implementation details are intentionally left vague, again.
```py
earth: st.Entity
points: list[np.array] = [ ] # in km
```

Curve drawing is now simply done:
```py
curve = st.vis.curves.DrawCurve(
    earth,
    color = [0.0, 0.0, 255.0, 1.0],
    closed = True,
    points = points)
```

Module aliasing is possible as desired, to shorten multiple calls to curve drawing utilities:
```py
curves = st.vis.curves
```

You can additionally make calls to `SetPoints()` and `GetPoints()`
to set and get points to draw as desired.

## Result of Examples
![Blue orbit about the Earth](https://github.com/user-attachments/assets/993aa1b6-a29e-4abb-a406-04fe79798ad8)