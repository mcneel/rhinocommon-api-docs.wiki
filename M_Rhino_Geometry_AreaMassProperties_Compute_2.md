# AreaMassProperties.Compute Method (Curve, Double)
 

Computes an AreaMassProperties for a closed planar curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static AreaMassProperties Compute(
	Curve closedPlanarCurve,
	double planarTolerance
)
```

**VB**<br />
``` VB
Public Shared Function Compute ( 
	closedPlanarCurve As Curve,
	planarTolerance As Double
) As AreaMassProperties
```


#### Parameters
&nbsp;<dl><dt>closedPlanarCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to measure.</dd><dt>planarTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />absolute tolerance used to insure the closed curve is planar</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties</a><br />The AreaMassProperties for the given curve or null on failure.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>When closedPlanarCurve is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties Class</a><br /><a href="Overload_Rhino_Geometry_AreaMassProperties_Compute">Compute Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />