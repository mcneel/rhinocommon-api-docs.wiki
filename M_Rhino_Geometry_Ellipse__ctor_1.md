# Ellipse Constructor (Point3d, Point3d, Point3d)
 

Initializes a new ellipse from a center point and the two semiaxes intersections.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Ellipse(
	Point3d center,
	Point3d second,
	Point3d third
)
```

**VB**<br />
``` VB
Public Sub New ( 
	center As Point3d,
	second As Point3d,
	third As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>center</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A center for the ellipse. The avarage of the foci.</dd><dt>second</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The intersection of the ellipse X axis with the ellipse itself.</dd><dt>third</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point that determines the radius along the Y semiaxis. 
If the point is at right angle with the (center - second point) vector, it will be the intersection of the ellipse Y axis with the ellipse itself.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Ellipse">Ellipse Structure</a><br /><a href="Overload_Rhino_Geometry_Ellipse__ctor">Ellipse Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />