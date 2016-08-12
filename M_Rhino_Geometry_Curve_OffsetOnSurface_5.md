# Curve.OffsetOnSurface Method (Surface, Double[], Double[], Double)
 

Offset this curve on a surface. This curve must lie on the surface. 
This overload allows to specify different offsets for different curve parameters.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve[] OffsetOnSurface(
	Surface surface,
	double[] curveParameters,
	double[] offsetDistances,
	double fittingTolerance
)
```

**VB**<br />
``` VB
Public Function OffsetOnSurface ( 
	surface As Surface,
	curveParameters As Double(),
	offsetDistances As Double(),
	fittingTolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A surface on which to offset.</dd><dt>curveParameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />Curve parameters corresponding to the offset distances.</dd><dt>offsetDistances</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />Distances to offset (+)left, (-)right.</dd><dt>fittingTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A fitting tolerance.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Offset curves on success, or null on failure.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If surface, curveParameters or offsetDistances are null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_OffsetOnSurface">OffsetOnSurface Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />