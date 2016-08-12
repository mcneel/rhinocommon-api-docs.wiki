# MeshTextureCoordinateList.ReverseTextureCoordinates Method 
 

Reverses one coordinate direction of the texture coordinates. 
The region of the bitmap the texture uses does not change. Either Us or Vs direction is flipped.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ReverseTextureCoordinates(
	int direction
)
```

**VB**<br />
``` VB
Public Function ReverseTextureCoordinates ( 
	direction As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
0 = first texture coordinate is reversed.

1 = second texture coordinate is reversed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded; otherwise, false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTextureCoordinateList">MeshTextureCoordinateList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />