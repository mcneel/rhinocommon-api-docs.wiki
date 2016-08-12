# Surface.Pushup Method (Curve, Double, Interval)
 

Computes a 3d curve that is the composite of a 2d curve and the surface map.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Pushup(
	Curve curve2d,
	double tolerance,
	Interval curve2dSubdomain
)
```

**VB**<br />
``` VB
Public Function Pushup ( 
	curve2d As Curve,
	tolerance As Double,
	curve2dSubdomain As Interval
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve2d</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />a 2d curve whose image is in the surface's domain.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the maximum acceptable distance from the returned 3d curve to the image of curve_2d on the surface.</dd><dt>curve2dSubdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The curve interval (a sub-domain of the original curve) to use.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />3d curve.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_Pushup">Pushup Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />