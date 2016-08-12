# MeshVertexList.GetTopologicalIndenticalVertices Method 
 

Gets a list of other vertices which are "topologically" identical to this vertex.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetTopologicalIndenticalVertices(
	int vertexIndex
)
```

**VB**<br />
``` VB
Public Function GetTopologicalIndenticalVertices ( 
	vertexIndex As Integer
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>vertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A vertex index in the mesh.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Array of indices of vertices that are topoligically the same as this vertex. The array includes vertexIndex. Returns null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexList">MeshVertexList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />