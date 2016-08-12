# Arc Constructor (Plane, Point3d, Double, Double)
 

Initializes a new aligned arc at the given center point, with a custom radius and angle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Arc(
	Plane plane,
	Point3d center,
	double radius,
	double angleRadians
)
```

**VB**<br />
``` VB
Public Sub New ( 
	plane As Plane,
	center As Point3d,
	radius As Double,
	angleRadians As Double
)
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Alignment plane for arc. The arc will be parallel to this plane.</dd><dt>center</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Center point for arc.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Radius of arc.</dd><dt>angleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Sweep angle of arc (in radians)</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="Overload_Rhino_Geometry_Arc__ctor">Arc Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />