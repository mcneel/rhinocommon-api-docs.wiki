# MeshTopologyEdgeList.SplitEdge Method (Int32, Double)
 

Divides a mesh edge to create two or more triangles

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SplitEdge(
	int topologyEdgeIndex,
	double t
)
```

**VB**<br />
``` VB
Public Function SplitEdge ( 
	topologyEdgeIndex As Integer,
	t As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>topologyEdgeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Edge to divide</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter along edge. This is the same as getting an EdgeLine and calling PointAt(t) on that line</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshTopologyEdgeList_SplitEdge">SplitEdge Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />