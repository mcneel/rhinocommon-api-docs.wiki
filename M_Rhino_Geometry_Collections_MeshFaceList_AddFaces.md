# MeshFaceList.AddFaces Method 
 

Appends a list of faces to the end of the mesh face list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int[] AddFaces(
	IEnumerable<MeshFace> faces
)
```

**VB**<br />
``` VB
Public Function AddFaces ( 
	faces As IEnumerable(Of MeshFace)
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>faces</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_MeshFace">MeshFace</a>)<br />Faces to add.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Indices of the newly created faces

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />