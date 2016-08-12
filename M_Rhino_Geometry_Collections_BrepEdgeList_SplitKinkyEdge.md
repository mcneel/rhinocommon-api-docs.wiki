# BrepEdgeList.SplitKinkyEdge Method 
 

Splits the edge into G1 pieces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SplitKinkyEdge(
	int edgeIndex,
	double kinkToleranceRadians
)
```

**VB**<br />
``` VB
Public Function SplitKinkyEdge ( 
	edgeIndex As Integer,
	kinkToleranceRadians As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>edgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of edge to test and split.</dd><dt>kinkToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The split tolerance in radians.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## Remarks
This function leaves deleted stuff in the brep. Call Brep.Compact() to remove deleted stuff.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepEdgeList">BrepEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />