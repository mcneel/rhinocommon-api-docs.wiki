# BoundingBox.ClosestPoint Method (Point3d, Boolean)
 

Finds the closest point on or in the boundingbox.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d ClosestPoint(
	Point3d point,
	bool includeInterior
)
```

**VB**<br />
``` VB
Public Function ClosestPoint ( 
	point As Point3d,
	includeInterior As Boolean
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Sample point.</dd><dt>includeInterior</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, the point is projected onto the boundary faces only, otherwise the interior of the box is also taken into consideration.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point on or in the box that is closest to the sample point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_ClosestPoint">ClosestPoint Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />