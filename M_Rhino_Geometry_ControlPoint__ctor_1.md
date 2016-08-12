# ControlPoint Constructor (Point3d, Double)
 

Constructs a new weighted control point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ControlPoint(
	Point3d pt,
	double weight
)
```

**VB**<br />
``` VB
Public Sub New ( 
	pt As Point3d,
	weight As Double
)
```


#### Parameters
&nbsp;<dl><dt>pt</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Coordinate of Control Point.</dd><dt>weight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Weight factor of Control Point. You should not use weights equal to or less than zero.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ControlPoint">ControlPoint Structure</a><br /><a href="Overload_Rhino_Geometry_ControlPoint__ctor">ControlPoint Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />