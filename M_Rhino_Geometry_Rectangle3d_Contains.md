# Rectangle3d.Contains Method (Point3d)
 

Determines if a point is included in this rectangle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public PointContainment Contains(
	Point3d pt
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	pt As Point3d
) As PointContainment
```


#### Parameters
&nbsp;<dl><dt>pt</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to test. The point will be projected onto the Rectangle plane before inclusion is determined.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PointContainment">PointContainment</a><br />Point Rectangle relationship.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d Structure</a><br /><a href="Overload_Rhino_Geometry_Rectangle3d_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />