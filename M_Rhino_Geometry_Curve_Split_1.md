# Curve.Split Method (Brep, Double, Double)
 

Splits a curve into pieces using a polysurface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve[] Split(
	Brep cutter,
	double tolerance,
	double angleToleranceRadians
)
```

**VB**<br />
``` VB
Public Function Split ( 
	cutter As Brep,
	tolerance As Double,
	angleToleranceRadians As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>cutter</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />A cutting surface or polysurface.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance for computing intersections.</dd><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="angleToleranceRadians"/> documentation for "M:Rhino.Geometry.Curve.Split(Rhino.Geometry.Brep,System.Double,System.Double)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of curves. This array can be empty.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_Split">Split Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />