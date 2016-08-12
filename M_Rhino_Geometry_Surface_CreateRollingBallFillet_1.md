# Surface.CreateRollingBallFillet Method (Surface, Surface, Double, Double)
 

Constructs a rolling ball fillet between two surfaces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Surface[] CreateRollingBallFillet(
	Surface surfaceA,
	Surface surfaceB,
	double radius,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateRollingBallFillet ( 
	surfaceA As Surface,
	surfaceB As Surface,
	radius As Double,
	tolerance As Double
) As Surface()
```


#### Parameters
&nbsp;<dl><dt>surfaceA</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A first surface.</dd><dt>surfaceB</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A second surface.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A radius value.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance value.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a>[]<br />A new array of rolling ball fillet surfaces; this array can be empty on failure.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If surfaceA or surfaceB are null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_CreateRollingBallFillet">CreateRollingBallFillet Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />