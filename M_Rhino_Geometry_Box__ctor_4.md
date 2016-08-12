# Box Constructor (Plane, IEnumerable(Point3d))
 

Initializes the smallest box that contains a set of points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Box(
	Plane basePlane,
	IEnumerable<Point3d> points
)
```

**VB**<br />
``` VB
Public Sub New ( 
	basePlane As Plane,
	points As IEnumerable(Of Point3d)
)
```


#### Parameters
&nbsp;<dl><dt>basePlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Orientation of the box.</dd><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to include, Invalid points will be ignored.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Box">Box Structure</a><br /><a href="Overload_Rhino_Geometry_Box__ctor">Box Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />