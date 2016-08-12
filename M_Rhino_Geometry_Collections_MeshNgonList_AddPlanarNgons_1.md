# MeshNgonList.AddPlanarNgons Method (Double, Int32, Int32, Boolean)
 

Add an ngon for each group of connected coplanar faces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int AddPlanarNgons(
	double planarTolerance,
	int minimumNgonVertexCount,
	int minimumNgonFaceCount,
	bool allowHoles
)
```

**VB**<br />
``` VB
Public Function AddPlanarNgons ( 
	planarTolerance As Double,
	minimumNgonVertexCount As Integer,
	minimumNgonFaceCount As Integer,
	allowHoles As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>planarTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />3d distance tolerance for coplanar test.</dd><dt>minimumNgonVertexCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Mininimum number of vertices for an ngon.</dd><dt>minimumNgonFaceCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Minimum number of faces for an ngon.</dd><dt>allowHoles</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines whether the ngon can have inner boundaries.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of ngons added to the mesh.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshNgonList_AddPlanarNgons">AddPlanarNgons Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />