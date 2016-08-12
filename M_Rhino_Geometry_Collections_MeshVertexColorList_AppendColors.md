# MeshVertexColorList.AppendColors Method 
 

Appends a collection of colors to the vertex color list. For the Mesh to be valid, the number of colors must match the number of vertices.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool AppendColors(
	Color[] colors
)
```

**VB**<br />
``` VB
Public Function AppendColors ( 
	colors As Color()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>colors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a>[]<br />Colors to append.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexColorList">MeshVertexColorList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />