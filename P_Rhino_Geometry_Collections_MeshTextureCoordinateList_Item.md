# MeshTextureCoordinateList.Item Property 
 

Gets or sets the texture coordinate at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point2f this[
	int index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As Integer
) As Point2f
	Get
	Set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of texture coordinates to access.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point2f">Point2f</a><br />The texture coordinate at [index].

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/hh192387" target="_blank">IReadOnlyList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a></td><td>Thrown when the index is invalid.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshTextureCoordinateList">MeshTextureCoordinateList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />