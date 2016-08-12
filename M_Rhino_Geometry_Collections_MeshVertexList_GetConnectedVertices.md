# MeshVertexList.GetConnectedVertices Method 
 

Gets indices of all vertices that form "edges" with a given vertex index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetConnectedVertices(
	int vertexIndex
)
```

**VB**<br />
``` VB
Public Function GetConnectedVertices ( 
	vertexIndex As Integer
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>vertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of a vertex to query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />An array of vertex indices that are connected with the specified vertex.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexList">MeshVertexList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />