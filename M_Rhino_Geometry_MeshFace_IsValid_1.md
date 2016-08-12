# MeshFace.IsValid Method (Point3d[])
 

Gets a value indicating whether or not this mesh face is considered to be valid. Unlike the simple IsValid function, this function takes actual point locations into account.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsValid(
	Point3d[] points
)
```

**VB**<br />
``` VB
Public Function IsValid ( 
	points As Point3d()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a>[]<br />Array of vertices with which to validate the face.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the face is considered valid, false if not.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="Overload_Rhino_Geometry_MeshFace_IsValid">IsValid Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />