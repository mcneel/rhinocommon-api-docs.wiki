# MeshTopologyEdgeList.EdgeLine Method 
 

Gets the 3d line along an edge.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Line EdgeLine(
	int topologyEdgeIndex
)
```

**VB**<br />
``` VB
Public Function EdgeLine ( 
	topologyEdgeIndex As Integer
) As Line
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The topology edge index.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Line">Line</a><br />Line along edge. If input is not valid, an Invalid Line is returned.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />