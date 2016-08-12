# BoundingBox.Contains Method (Point3d, Boolean)
 

Tests a point for BoundingBox inclusion.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	Point3d point,
	bool strict
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	point As Point3d,
	strict As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to test.</dd><dt>strict</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the point needs to be fully on the inside of the BoundingBox. I.e. coincident points will be considered 'outside'.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />
If 'strict' is affirmative, true if the point is inside this boundingbox; false if it is on the surface or outside.

If 'strict' is negative, true if the point is on the surface or on the inside of the boundingbox; otherwise false.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />