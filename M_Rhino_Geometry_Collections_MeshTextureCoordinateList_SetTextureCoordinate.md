# MeshTextureCoordinateList.SetTextureCoordinate Method (Int32, Point2f)
 

Sets or adds a texture coordinate to the Texture Coordinate List. 
If [index] is less than [Count], the existing coordinate at [index] will be modified.

If [index] equals [Count], a new coordinate is appended to the end of the coordinate list.

If [index] is larger than [Count], the function will return false.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetTextureCoordinate(
	int index,
	Point2f tc
)
```

**VB**<br />
``` VB
Public Function SetTextureCoordinate ( 
	index As Integer,
	tc As Point2f
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of texture coordinate to set.</dd><dt>tc</dt><dd>Type: <a href="T_Rhino_Geometry_Point2f">Rhino.Geometry.Point2f</a><br />Texture coordinate point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTextureCoordinateList">MeshTextureCoordinateList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinate">SetTextureCoordinate Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />