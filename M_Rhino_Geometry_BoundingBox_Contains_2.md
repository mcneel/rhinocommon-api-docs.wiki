# BoundingBox.Contains Method (Point3d)
 

Tests a point for boundingbox inclusion. This is the same as calling Contains(point, false)

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	Point3d point
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	point As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the point is on the inside of or coincident with this boundingbox; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />