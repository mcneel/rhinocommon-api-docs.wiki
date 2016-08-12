# Surface.ShortPath Method 
 

Constructs a geodesic between 2 points, used by ShortPath command in Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve ShortPath(
	Point2d start,
	Point2d end,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function ShortPath ( 
	start As Point2d,
	end As Point2d,
	tolerance As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />start point of curve in parameter space. Points must be distinct in the domain of thie surface.</dd><dt>end</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />end point of curve in parameter space. Points must be distinct in the domain of thie surface.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance used in fitting discrete solution.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />a geodesic curve on the surface on success. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />