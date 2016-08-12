# Curve.Contains Method (Point3d, Plane)
 

Computes the relationship between a point and a closed curve region. This curve must be closed or the return value will be Unset.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public PointContainment Contains(
	Point3d testPoint,
	Plane plane
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	testPoint As Point3d,
	plane As Plane
) As PointContainment
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to test.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane in in which to compare point and region.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PointContainment">PointContainment</a><br />Relationship between point and curve region.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />