# MeshTopologyEdgeList.GetEdgeIndex Method 
 

Returns index of edge that connects topological vertices. returns -1 if no edge is found.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int GetEdgeIndex(
	int topologyVertex1,
	int topologyVertex2
)
```

**VB**<br />
``` VB
Public Function GetEdgeIndex ( 
	topologyVertex1 As Integer,
	topologyVertex2 As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>topologyVertex1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The first topology vertex index.</dd><dt>topologyVertex2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The second topology vertex index.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The edge index.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />