# NurbsCurvePointList.ValidateSpacing Method 
 

Simple check of distance between adjacent control points

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ValidateSpacing(
	double closeTolerance,
	double stackTolerance,
	out int[] closeIndices,
	out int[] stackedIndices
)
```

**VB**<br />
``` VB
Public Function ValidateSpacing ( 
	closeTolerance As Double,
	stackTolerance As Double,
	<OutAttribute> ByRef closeIndices As Integer(),
	<OutAttribute> ByRef stackedIndices As Integer()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>closeTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use for determining if control points are 'close'</dd><dt>stackTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use for determining if control points are 'stacked'</dd><dt>closeIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />indices of 'close' points are returned in this array</dd><dt>stackedIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />indices of 'stacked' points are returned in this array</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if close or stacked indices are found

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsCurvePointList">NurbsCurvePointList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />