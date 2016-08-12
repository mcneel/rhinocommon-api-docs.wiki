# MeshNgonList.GetNgon Method 
 

Returns the mesh ngon at the given index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MeshNgon GetNgon(
	int index
)
```

**VB**<br />
``` VB
Public Function GetNgon ( 
	index As Integer
) As MeshNgon
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of ngon to get. Must be larger than or equal to zero and smaller than the Ngon Count of the mesh.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a><br />The mesh ngon at the given index. This ngon can be MeshNgon.Empty.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />