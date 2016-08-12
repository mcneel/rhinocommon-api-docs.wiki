# BoundingBox.Union Method (Point3d)
 

Updates this BoundingBox to represent the union of itself and a point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Union(
	Point3d point
)
```

**VB**<br />
``` VB
Public Sub Union ( 
	point As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to include in the union.</dd></dl>

## Remarks
If this boundingbox is InValid then the union will be the BoundingBox containing only the point. If the point is InValid, this BoundingBox will remain unchanged.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Union">Union Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />