# MeshFaceList.GetFaceVertices Method 
 

Gets the 3D location of the vertices forming a face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool GetFaceVertices(
	int faceIndex,
	out Point3f a,
	out Point3f b,
	out Point3f c,
	out Point3f d
)
```

**VB**<br />
``` VB
Public Function GetFaceVertices ( 
	faceIndex As Integer,
	<OutAttribute> ByRef a As Point3f,
	<OutAttribute> ByRef b As Point3f,
	<OutAttribute> ByRef c As Point3f,
	<OutAttribute> ByRef d As Point3f
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A face index.</dd><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A first point. This out argument is assigned during the call.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A second point. This out argument is assigned during the call.</dd><dt>c</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A third point. This out argument is assigned during the call.</dd><dt>d</dt><dd>Type: <a href="T_Rhino_Geometry_Point3f">Rhino.Geometry.Point3f</a><br />A fourth point. This out argument is assigned during the call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded, otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />