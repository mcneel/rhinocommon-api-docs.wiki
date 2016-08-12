# MeshNgonList.GetNgonBoundary Method 
 

Get a list of vertices that form the boundary of a face set. This is often use to get n-gon boundaries.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] GetNgonBoundary(
	IEnumerable<int> ngonFaceIndexList
)
```

**VB**<br />
``` VB
Public Function GetNgonBoundary ( 
	ngonFaceIndexList As IEnumerable(Of Integer)
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>ngonFaceIndexList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />List of mesh face indices.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />List of mesh vertex indices that form the boundary of the face set.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshNgonList">MeshNgonList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />