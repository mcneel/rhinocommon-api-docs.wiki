# Rectangle3d.Contains Method (Double, Double)
 

Determines if two plane parameters are included in this rectangle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public PointContainment Contains(
	double x,
	double y
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	x As Double,
	y As Double
) As PointContainment
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter along base plane X direction.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter along base plane Y direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PointContainment">PointContainment</a><br />Parameter Rectangle relationship.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d Structure</a><br /><a href="Overload_Rhino_Geometry_Rectangle3d_Contains">Contains Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />