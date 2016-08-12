# Curve.Split Method (Surface, Double)
 

**Note: This API is now obsolete.**

Splits a curve into pieces using a surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes an angle tolerance")]
public Curve[] Split(
	Surface cutter,
	double tolerance
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes an angle tolerance")>
Public Function Split ( 
	cutter As Surface,
	tolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>cutter</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A cutting surface or polysurface.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance for computing intersections.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of curves. This array can be empty.

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Split">Split Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />