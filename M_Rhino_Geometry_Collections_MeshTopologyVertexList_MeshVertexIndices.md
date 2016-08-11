# MeshTopologyVertexList.MeshVertexIndices Method 
 

Gets all indices of the mesh vertices that a given topology vertex represents.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int[] MeshVertexIndices(
	int topologyVertexIndex
)
```

**VB**<br />
``` VB
Public Function MeshVertexIndices ( 
	topologyVertexIndex As Integer
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>topologyVertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of a topology vertex in Mesh.TopologyVertices to query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Indices of all vertices that in Mesh.Vertices that a topology vertex represents.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyVertexList">MeshTopologyVertexList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />