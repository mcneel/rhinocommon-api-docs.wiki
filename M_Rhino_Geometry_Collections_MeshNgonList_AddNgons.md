# MeshNgonList.AddNgons Method 
 

Appends a list of ngons to the end of the mesh ngon list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] AddNgons(
	IEnumerable<MeshNgon> ngons
)
```

**VB**<br />
``` VB
Public Function AddNgons ( 
	ngons As IEnumerable(Of MeshNgon)
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>ngons</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a>)<br />Ngons to add.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Indices of the newly created ngons

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />