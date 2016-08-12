# MeshTopologyEdgeList.IsHidden Method 
 

Returns true if the topological edge is hidden. The mesh topology edge is hidden only if either of its mesh topology vertices is hidden.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsHidden(
	int topologyEdgeIndex
)
```

**VB**<br />
``` VB
Public Function IsHidden ( 
	topologyEdgeIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An index of a topology edge in <a href="P_Rhino_Geometry_Mesh_TopologyEdges">TopologyEdges</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if mesh topology edge is hidden.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />