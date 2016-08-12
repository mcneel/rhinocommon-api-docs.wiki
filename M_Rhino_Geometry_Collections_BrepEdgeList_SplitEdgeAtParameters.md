# BrepEdgeList.SplitEdgeAtParameters Method 
 

Splits an edge at the specified parameters.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int SplitEdgeAtParameters(
	int edgeIndex,
	IEnumerable<double> edgeParameters
)
```

**VB**<br />
``` VB
Public Function SplitEdgeAtParameters ( 
	edgeIndex As Integer,
	edgeParameters As IEnumerable(Of Double)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>edgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the edge to be addressed.</dd><dt>edgeParameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />The parameter along that edge.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of splits applied to the edge.

## Remarks
This function leaves deleted stuff in the brep. Call Brep.Compact() to remove deleted stuff.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepEdgeList">BrepEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />