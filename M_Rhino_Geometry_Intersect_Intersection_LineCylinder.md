# Intersection.LineCylinder Method 
 

Intersects a line with a cylinder using exact calculations.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static LineCylinderIntersection LineCylinder(
	Line line,
	Cylinder cylinder,
	out Point3d intersectionPoint1,
	out Point3d intersectionPoint2
)
```

**VB**<br />
``` VB
Public Shared Function LineCylinder ( 
	line As Line,
	cylinder As Cylinder,
	<OutAttribute> ByRef intersectionPoint1 As Point3d,
	<OutAttribute> ByRef intersectionPoint2 As Point3d
) As LineCylinderIntersection
```


#### Parameters
&nbsp;<dl><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Line for intersection.</dd><dt>cylinder</dt><dd>Type: <a href="T_Rhino_Geometry_Cylinder">Rhino.Geometry.Cylinder</a><br />Cylinder for intersection.</dd><dt>intersectionPoint1</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />First intersection point.</dd><dt>intersectionPoint2</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Second intersection point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Intersect_LineCylinderIntersection">LineCylinderIntersection</a><br />If None is returned, the first point is the point on the line closest to the cylinder and the second point is the point on the cylinder closest to the line. 
If <a href="T_Rhino_Geometry_Intersect_LineCylinderIntersection">Single</a> is returned, the first point is the point on the line and the second point is the same point on the cylinder.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />