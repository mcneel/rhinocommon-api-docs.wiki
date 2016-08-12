# RevSurface.Create Method (Line, Line)
 

Constructs a new surface of revolution from a generatrix line and an axis. 
If the operation succeeds, results can be (truncated) cones, cylinders and circular hyperboloids.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RevSurface Create(
	Line revoluteLine,
	Line axisOfRevolution
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	revoluteLine As Line,
	axisOfRevolution As Line
) As RevSurface
```


#### Parameters
&nbsp;<dl><dt>revoluteLine</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />A generatrix.</dd><dt>axisOfRevolution</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />An axis.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RevSurface">RevSurface</a><br />A new surface of revolution, or null if any of the inputs is invalid or on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RevSurface">RevSurface Class</a><br /><a href="Overload_Rhino_Geometry_RevSurface_Create">Create Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />