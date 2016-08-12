# MeshVertexColorList.SetColor Method (Int32, Int32, Int32, Int32)
 

Sets or adds a vertex color to the color List. 
If [index] is less than [Count], the existing vertex at [index] will be modified.

If [index] equals [Count], a new vertex is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetColor(
	int index,
	int red,
	int green,
	int blue
)
```

**VB**<br />
``` VB
Public Function SetColor ( 
	index As Integer,
	red As Integer,
	green As Integer,
	blue As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of vertex color to set. If index equals Count, then the color will be appended.</dd><dt>red</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Red component of vertex color. Value must be in the 0~255 range.</dd><dt>green</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Green component of vertex color. Value must be in the 0~255 range.</dd><dt>blue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Blue component of vertex color. Value must be in the 0~255 range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexColorList">MeshVertexColorList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshVertexColorList_SetColor">SetColor Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />