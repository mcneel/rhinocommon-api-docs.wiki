# MeshTopologyEdgeList.GetConnectedFaces Method (Int32, Boolean[])
 

Gets indices of faces connected to an edge.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetConnectedFaces(
	int topologyEdgeIndex,
	out bool[] faceOrientationMatchesEdgeDirection
)
```

**VB**<br />
``` VB
Public Function GetConnectedFaces ( 
	topologyEdgeIndex As Integer,
	<OutAttribute> ByRef faceOrientationMatchesEdgeDirection As Boolean()
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An index of a topology edge that is queried.</dd><dt>faceOrientationMatchesEdgeDirection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a>[]<br />An array of Boolean values that explains whether each face direction matches the direction of the specified edge.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />An array of face indices the edge borders. This might be empty on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshTopologyEdgeList_GetConnectedFaces">GetConnectedFaces Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />