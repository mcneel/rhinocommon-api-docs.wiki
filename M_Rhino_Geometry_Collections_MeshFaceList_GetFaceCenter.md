# MeshFaceList.GetFaceCenter Method 
 

Gets the center point of a face. 
For a triangular face, this is the centroid or barycenter.

For a quad, this is the avarage of four coner points.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d GetFaceCenter(
	int faceIndex
)
```

**VB**<br />
``` VB
Public Function GetFaceCenter ( 
	faceIndex As Integer
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A face index.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The center point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />