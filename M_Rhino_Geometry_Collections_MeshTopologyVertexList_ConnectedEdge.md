# MeshTopologyVertexList.ConnectedEdge Method 
 

Gets a particular edge that is connected to a topological vertex. 
Call TopologyVertices.SortVertices before this if you are interested in ordered edges.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int ConnectedEdge(
	int topologyVertexIndex,
	int edgeAtVertexIndex
)
```

**VB**<br />
``` VB
Public Function ConnectedEdge ( 
	topologyVertexIndex As Integer,
	edgeAtVertexIndex As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>topologyVertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of a topology vertex in Mesh.TopologyVertices.</dd><dt>edgeAtVertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of the edge at the vertex.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the connected edge.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyVertexList">MeshTopologyVertexList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />