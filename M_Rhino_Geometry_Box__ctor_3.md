# Box Constructor (Plane, Interval, Interval, Interval)
 

Initializes a new box from a base Plane and three Intervals.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Box(
	Plane basePlane,
	Interval xSize,
	Interval ySize,
	Interval zSize
)
```

**VB**<br />
``` VB
Public Sub New ( 
	basePlane As Plane,
	xSize As Interval,
	ySize As Interval,
	zSize As Interval
)
```


#### Parameters
&nbsp;<dl><dt>basePlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Orientation plane of the box.</dd><dt>xSize</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Dimensions along the base plane X-Axis.</dd><dt>ySize</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Dimensions along the base plane Y-Axis.</dd><dt>zSize</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Dimensions along the base plane Z-Axis.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Box">Box Structure</a><br /><a href="Overload_Rhino_Geometry_Box__ctor">Box Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />