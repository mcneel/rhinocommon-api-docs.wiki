# Arc Constructor (Circle, Interval)
 

Initializes a new instance of an arc from a base circle and an interval of angles.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Arc(
	Circle circle,
	Interval angleIntervalRadians
)
```

**VB**<br />
``` VB
Public Sub New ( 
	circle As Circle,
	angleIntervalRadians As Interval
)
```


#### Parameters
&nbsp;<dl><dt>circle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />Circle to base arc upon.</dd><dt>angleIntervalRadians</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Increasing angle interval in radians with angleIntervalRadians.Length() <= 2.0*Math.PI.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="Overload_Rhino_Geometry_Arc__ctor">Arc Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />