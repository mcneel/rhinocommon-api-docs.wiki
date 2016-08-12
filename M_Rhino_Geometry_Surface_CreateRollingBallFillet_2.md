# Surface.CreateRollingBallFillet Method (Surface, Boolean, Surface, Boolean, Double, Double)
 

Constructs a rolling ball fillet between two surfaces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Surface[] CreateRollingBallFillet(
	Surface surfaceA,
	bool flipA,
	Surface surfaceB,
	bool flipB,
	double radius,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateRollingBallFillet ( 
	surfaceA As Surface,
	flipA As Boolean,
	surfaceB As Surface,
	flipB As Boolean,
	radius As Double,
	tolerance As Double
) As Surface()
```


#### Parameters
&nbsp;<dl><dt>surfaceA</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A first surface.</dd><dt>flipA</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A value that indicates whether A should be used in flipped mode.</dd><dt>surfaceB</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />A second surface.</dd><dt>flipB</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A value that indicates whether B should be used in flipped mode.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A radius value.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance value.</dd></dl>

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