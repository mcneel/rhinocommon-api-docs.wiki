# MeshNgonList.Item Property 
 

Returns the mesh ngon at the given index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MeshNgon this[
	int index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As Integer
) As MeshNgon
	Get
	Set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of face to get. Must be larger than or equal to zero and smaller than the Face Count of the mesh.</dd></dl>

#### Property Value
Type: <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/hh192387" target="_blank">IReadOnlyList(T).Item(Int32)</a><br />

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />