# Circle Constructor (Point3d, Vector3d, Point3d)
 

Initializes a circle from two 3d points and a tangent at the first point. The start/end of the circle is at point "startPoint".

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Circle(
	Point3d startPoint,
	Vector3d tangentAtP,
	Point3d pointOnCircle
)
```

**VB**<br />
``` VB
Public Sub New ( 
	startPoint As Point3d,
	tangentAtP As Vector3d,
	pointOnCircle As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>startPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Start point of circle.</dd><dt>tangentAtP</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Tangent vector at start.</dd><dt>pointOnCircle</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point coincident with desired circle.</dd></dl>

## Remarks
May create an Invalid circle

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="Overload_Rhino_Geometry_Circle__ctor">Circle Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />