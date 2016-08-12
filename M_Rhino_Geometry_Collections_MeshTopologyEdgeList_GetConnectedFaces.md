# MeshTopologyEdgeList.GetConnectedFaces Method (Int32)
 

Gets indices of faces connected to an edge.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetConnectedFaces(
	int topologyEdgeIndex
)
```

**VB**<br />
``` VB
Public Function GetConnectedFaces ( 
	topologyEdgeIndex As Integer
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An index of a topology edge that is queried.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />An array of face indices the edge borders. This might be empty on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshTopologyEdgeList_GetConnectedFaces">GetConnectedFaces Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />