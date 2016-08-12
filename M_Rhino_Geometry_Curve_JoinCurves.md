# Curve.JoinCurves Method (IEnumerable(Curve))
 

Joins a collection of curve segments together.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] JoinCurves(
	IEnumerable<Curve> inputCurves
)
```

**VB**<br />
``` VB
Public Shared Function JoinCurves ( 
	inputCurves As IEnumerable(Of Curve)
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>inputCurves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />Curve segments to join.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of curves which contains.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_JoinCurves">JoinCurves Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />