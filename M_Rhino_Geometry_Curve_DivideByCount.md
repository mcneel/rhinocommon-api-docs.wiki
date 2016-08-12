# Curve.DivideByCount Method (Int32, Boolean)
 

Divide the curve into a number of equal-length segments.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double[] DivideByCount(
	int segmentCount,
	bool includeEnds
)
```

**VB**<br />
``` VB
Public Function DivideByCount ( 
	segmentCount As Integer,
	includeEnds As Boolean
) As Double()
```


#### Parameters
&nbsp;<dl><dt>segmentCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Segment count. Note that the number of division points may differ from the segment count.</dd><dt>includeEnds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the points at the start and end of the curve are included.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>[]<br />List of curve parameters at the division points on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_DivideByCount">DivideByCount Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />