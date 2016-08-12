# Mesh.CreateFromBox Method (BoundingBox, Int32, Int32, Int32)
 

Constructs new mesh that matches a bounding box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh CreateFromBox(
	BoundingBox box,
	int xCount,
	int yCount,
	int zCount
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromBox ( 
	box As BoundingBox,
	xCount As Integer,
	yCount As Integer,
	zCount As Integer
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />A box to use for creation.</dd><dt>xCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in x-direction.</dd><dt>yCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in y-direction.</dd><dt>zCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of faces in z-direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new brep, or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_CreateFromBox">CreateFromBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />