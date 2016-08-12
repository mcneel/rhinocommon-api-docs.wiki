# Brep.CreatePipe Method (Curve, Double, Boolean, PipeCapMode, Boolean, Double, Double)
 

Creates a single walled pipe

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreatePipe(
	Curve rail,
	double radius,
	bool localBlending,
	PipeCapMode cap,
	bool fitRail,
	double absoluteTolerance,
	double angleToleranceRadians
)
```

**VB**<br />
``` VB
Public Shared Function CreatePipe ( 
	rail As Curve,
	radius As Double,
	localBlending As Boolean,
	cap As PipeCapMode,
	fitRail As Boolean,
	absoluteTolerance As Double,
	angleToleranceRadians As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>rail</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />the path curve for the pipe</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />radius of the pipe</dd><dt>localBlending</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If True, Local (pipe radius stays constant at the ends and changes more rapidly in the middle) is applied. If False, Global (radius is linearly blended from one end to the other, creating pipes that taper from one radius to the other) is applied</dd><dt>cap</dt><dd>Type: <a href="T_Rhino_Geometry_PipeCapMode">Rhino.Geometry.PipeCapMode</a><br />end cap mode</dd><dt>fitRail</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If the curve is a polycurve of lines and arcs, the curve is fit and a single surface is created; otherwise the result is a polysurface with joined surfaces created from the polycurve segments.</dd><dt>absoluteTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The sweeping and fitting tolerance. If you are unsure what to use, then use the document's absolute tolerance</dd><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The angle tolerance. If you are unsure what to use, then either use the document's angle tolerance in radians</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />Array of created pipes on success

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreatePipe">CreatePipe Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />