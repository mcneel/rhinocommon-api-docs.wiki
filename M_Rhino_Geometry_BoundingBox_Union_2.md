# BoundingBox.Union Method (BoundingBox, Point3d)
 

Returns a new BoundingBox that represents the union of a bounding box and a point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static BoundingBox Union(
	BoundingBox box,
	Point3d point
)
```

**VB**<br />
``` VB
Public Shared Function Union ( 
	box As BoundingBox,
	point As Point3d
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Box to include in the union.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to include in the union.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />The BoundingBox that contains both the box and the point.

## Remarks
Invalid boxes and points are ignored and will not affect the union.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Union">Union Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />