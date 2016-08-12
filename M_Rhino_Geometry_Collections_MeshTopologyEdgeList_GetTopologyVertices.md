# MeshTopologyEdgeList.GetTopologyVertices Method 
 

Gets the two topology vertices for a given topology edge.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public IndexPair GetTopologyVertices(
	int topologyEdgeIndex
)
```

**VB**<br />
``` VB
Public Function GetTopologyVertices ( 
	topologyEdgeIndex As Integer
) As IndexPair
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An index of a topology edge.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_IndexPair">IndexPair</a><br />The pair of vertex indices the edge connects.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />