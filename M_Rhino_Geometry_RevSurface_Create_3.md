# RevSurface.Create Method (Line, Line, Double, Double)
 

Constructs a new surface of revolution from a generatrix line and an axis. 
This overload accepts a slice start and end angles.

Results can be (truncated) cones, cylinders and circular hyperboloids, or can fail.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RevSurface Create(
	Line revoluteLine,
	Line axisOfRevolution,
	double startAngleRadians,
	double endAngleRadians
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	revoluteLine As Line,
	axisOfRevolution As Line,
	startAngleRadians As Double,
	endAngleRadians As Double
) As RevSurface
```


#### Parameters
&nbsp;<dl><dt>revoluteLine</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />A generatrix.</dd><dt>axisOfRevolution</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />An axis.</dd><dt>startAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />An angle in radias for the start.</dd><dt>endAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />An angle in radias for the end.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RevSurface">RevSurface</a><br />A new surface of revolution, or null if any of the inputs is invalid or on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RevSurface">RevSurface Class</a><br /><a href="Overload_Rhino_Geometry_RevSurface_Create">Create Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />