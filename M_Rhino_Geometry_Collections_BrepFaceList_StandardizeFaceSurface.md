# BrepFaceList.StandardizeFaceSurface Method 
 

Standardizes the relationship between a BrepFace and the 3d surface it uses. When done, the face will be the only face that references its 3d surface, and the orientations of the face and 3d surface will be the same.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool StandardizeFaceSurface(
	int faceIndex
)
```

**VB**<br />
``` VB
Public Function StandardizeFaceSurface ( 
	faceIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the face.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />