# Transform.Scale Method (Plane, Double, Double, Double)
 

Constructs a new non-uniform scaling transformation with a specified scaling anchor point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Scale(
	Plane plane,
	double xScaleFactor,
	double yScaleFactor,
	double zScaleFactor
)
```

**VB**<br />
``` VB
Public Shared Function Scale ( 
	plane As Plane,
	xScaleFactor As Double,
	yScaleFactor As Double,
	zScaleFactor As Double
) As Transform
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Defines the center and orientation of the scaling operation.</dd><dt>xScaleFactor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Scaling factor along the anchor plane X-Axis direction.</dd><dt>yScaleFactor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Scaling factor along the anchor plane Y-Axis direction.</dd><dt>zScaleFactor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Scaling factor along the anchor plane Z-Axis direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which scales geometry non-uniformly.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Scale">Scale Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />