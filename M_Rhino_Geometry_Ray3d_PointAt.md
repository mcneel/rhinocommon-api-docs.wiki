# Ray3d.PointAt Method 
 

Evaluates a point along the ray.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Point3d PointAt(
	double t
)
```

**VB**<br />
``` VB
Public Function PointAt ( 
	t As Double
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The t parameter.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />A point at (Direction*t + Position).

## See Also


#### Reference
<a href="T_Rhino_Geometry_Ray3d">Ray3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />