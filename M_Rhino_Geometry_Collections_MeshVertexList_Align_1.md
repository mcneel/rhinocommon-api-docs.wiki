# MeshVertexList.Align Method (Double, IEnumerable(Boolean))
 

Moves mesh vertices that belong to naked edges to neighboring vertices, within the specified distance. 
This forces unaligned mesh vertices to the same location and is helpful to clean meshes for 3D printing.

See the 
```
_AlignMeshVertices
```
 Rhino command for more information.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int Align(
	double distance,
	IEnumerable<bool> whichVertices = null
)
```

**VB**<br />
``` VB
Public Function Align ( 
	distance As Double,
	Optional whichVertices As IEnumerable(Of Boolean) = Nothing
) As Integer
```


#### Parameters
&nbsp;<dl><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Distance that should not be exceed when modifying the mesh.</dd><dt>whichVertices (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />If not null, defines which vertices should be considered for adjustment.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />If the operation succeeded, the number of moved vertices, or -1 on error.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexList">MeshVertexList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshVertexList_Align">Align Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />