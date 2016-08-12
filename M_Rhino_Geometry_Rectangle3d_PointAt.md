# Rectangle3d.PointAt Method (Double)
 

Gets a point along the rectangle boundary.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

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
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter along rectangle boundary. Valid values range from 0.0 to 4.0, where each integer domain represents a single boundary edge.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point at the given boundary parameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d Structure</a><br /><a href="Overload_Rhino_Geometry_Rectangle3d_PointAt">PointAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />