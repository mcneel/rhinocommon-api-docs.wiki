# MeshNgonList.NgonIndexFromFaceIndex Method 
 

Returns the index of a mesh ngon the face belongs to.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int NgonIndexFromFaceIndex(
	int meshFaceIndex
)
```

**VB**<br />
``` VB
Public Function NgonIndexFromFaceIndex ( 
	meshFaceIndex As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>meshFaceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of a mesh face.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the mesh ngon the face belongs to or -1 if the face does not belong to an ngon.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />