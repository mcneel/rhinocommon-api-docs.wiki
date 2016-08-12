# Plane.PointAt Method (Double, Double, Double)
 

Evaluate a point on the plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d PointAt(
	double u,
	double v,
	double w
)
```

**VB**<br />
``` VB
Public Function PointAt ( 
	u As Double,
	v As Double,
	w As Double
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />evaulation parameter.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />evaulation parameter.</dd><dt>w</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />evaulation parameter.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />plane.origin + u*plane.xaxis + v*plane.yaxis + z*plane.zaxis.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="Overload_Rhino_Geometry_Plane_PointAt">PointAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />