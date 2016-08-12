# MeshTopologyEdgeList.IsSwappableEdge Method 
 

Determines if a mesh edge index is valid input for <a href="M_Rhino_Geometry_Collections_MeshTopologyEdgeList_SwapEdge">SwapEdge(Int32)</a>.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsSwappableEdge(
	int topologyEdgeIndex
)
```

**VB**<br />
``` VB
Public Function IsSwappableEdge ( 
	topologyEdgeIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An index of a topology edge in <a href="P_Rhino_Geometry_Mesh_TopologyEdges">TopologyEdges</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if edge can be swapped.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />