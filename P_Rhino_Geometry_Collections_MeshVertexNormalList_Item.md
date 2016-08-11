# MeshVertexNormalList.Item Property 
 

Gets or sets the vertex at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Vector3f this[
	int index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As Integer
) As Vector3f
	Get
	Set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of control vertex to access.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3f">Vector3f</a><br />The control vertex at [index].

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a></td><td>Thrown when the index is invalid.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshVertexNormalList">MeshVertexNormalList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />