# Curve.CreateFilletCornersCurve Method 
 

Rounds the corners of a kinked curve with arcs of a single, specified radius.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve CreateFilletCornersCurve(
	Curve curve,
	double radius,
	double tolerance,
	double angleTolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateFilletCornersCurve ( 
	curve As Curve,
	radius As Double,
	tolerance As Double,
	angleTolerance As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The curve to fillet.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The fillet radius.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The tolerance. When in doubt, use the document's model space absolute tolerance.</dd><dt>angleTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The angle tolerance in radians. When in doubt, use the document's model space angle tolerance.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The filleted curve if successful. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />