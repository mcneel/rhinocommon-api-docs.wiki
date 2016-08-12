# Curve.PullToBrepFace Method (Curve, BrepFace, Double)
 

Pull a curve to a BrepFace using closest point projection.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] PullToBrepFace(
	Curve curve,
	BrepFace face,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function PullToBrepFace ( 
	curve As Curve,
	face As BrepFace,
	tolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to pull.</dd><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />Brepface that pulls.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for pulling.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of pulled curves, or an empty array on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_PullToBrepFace">PullToBrepFace Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />