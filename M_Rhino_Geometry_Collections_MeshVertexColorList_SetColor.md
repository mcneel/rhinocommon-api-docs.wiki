# MeshVertexColorList.SetColor Method (MeshFace, Color)
 

Sets a color at the three or four vertex indices of a specified face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetColor(
	MeshFace face,
	Color color
)
```

**VB**<br />
``` VB
Public Function SetColor ( 
	face As MeshFace,
	color As Color
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_MeshFace">Rhino.Geometry.MeshFace</a><br />A face to use to retrieve indices.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />A color.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success; false on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexColorList">MeshVertexColorList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshVertexColorList_SetColor">SetColor Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />