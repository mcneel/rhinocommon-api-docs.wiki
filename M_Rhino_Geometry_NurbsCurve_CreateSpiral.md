# NurbsCurve.CreateSpiral Method (Curve, Double, Double, Point3d, Double, Double, Double, Double, Int32)
 

Create a C2 non-rational uniform cubic NURBS approximation of a swept helix or spiral.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsCurve CreateSpiral(
	Curve railCurve,
	double t0,
	double t1,
	Point3d radiusPoint,
	double pitch,
	double turnCount,
	double radius0,
	double radius1,
	int pointsPerTurn
)
```

**VB**<br />
``` VB
Public Shared Function CreateSpiral ( 
	railCurve As Curve,
	t0 As Double,
	t1 As Double,
	radiusPoint As Point3d,
	pitch As Double,
	turnCount As Double,
	radius0 As Double,
	radius1 As Double,
	pointsPerTurn As Integer
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>railCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The rail curve.</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Starting portion of rail curve's domain to sweep along.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Ending portion of rail curve's domain to sweep along.</dd><dt>radiusPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point used only to get a vector that is perpedicular to the axis. In particular, this vector must not be (anti)parallel to the axis vector.</dd><dt>pitch</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The pitch. Positive values produce counter-clockwise orientation, negative values produce clockwise orientation.</dd><dt>turnCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The turn count. If != 0, then the resulting helix will have this many turns. If = 0, then pitch must be != 0 and the approximate distance between turns will be set to pitch. Positive values produce counter-clockwise orientation, negitive values produce clockwise orientation.</dd><dt>radius0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The starting radius. At least one radii must benonzero. Negative values are allowed.</dd><dt>radius1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The ending radius. At least ont radii must be nonzero. Negative values are allowed.</dd><dt>pointsPerTurn</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of points to intepolate per turn. Must be greater than 4. When in doubt, use 12.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />NurbsCurve on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="Overload_Rhino_Geometry_NurbsCurve_CreateSpiral">CreateSpiral Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />