# Surface.Pullback Method (Curve, Double, Interval)
 

Pulls a 3d curve back to the surface's parameter space.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve Pullback(
	Curve curve3d,
	double tolerance,
	Interval curve3dSubdomain
)
```

**VB**<br />
``` VB
Public Function Pullback ( 
	curve3d As Curve,
	tolerance As Double,
	curve3dSubdomain As Interval
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve3d</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />A curve.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the maximum acceptable 3d distance between from surface(curve_2d(t)) to the locus of points on the surface that are closest to curve_3d.</dd><dt>curve3dSubdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />A subdomain of the curve to sample.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />2d curve.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_Pullback">Pullback Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />