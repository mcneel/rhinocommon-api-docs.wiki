# MeshTopologyVertexList.ConnectedTopologyVertices Method (Int32)
 

Gets all topological vertices that are connected to a given vertex.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] ConnectedTopologyVertices(
	int topologyVertexIndex
)
```

**VB**<br />
``` VB
Public Function ConnectedTopologyVertices ( 
	topologyVertexIndex As Integer
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>topologyVertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of a topology vertex in Mesh.TopologyVertices.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Indices of all topological vertices that are connected to this topological vertex. null if no vertices are connected to this vertex.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyVertexList">MeshTopologyVertexList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshTopologyVertexList_ConnectedTopologyVertices">ConnectedTopologyVertices Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />