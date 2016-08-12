# MeshNgon.Set Method 
 

Set the ngon vertex and face index lists.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Set(
	IList<int> meshVertexIndexList,
	IList<int> meshFaceIndexList
)
```

**VB**<br />
``` VB
Public Sub Set ( 
	meshVertexIndexList As IList(Of Integer),
	meshFaceIndexList As IList(Of Integer)
)
```


#### Parameters
&nbsp;<dl><dt>meshVertexIndexList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />A list of mesh vertex indexes that define the outer boundary of the ngon. The mesh vertex indexes must be in the correct order.</dd><dt>meshFaceIndexList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />A list of mesh face indexes that define the interior of the ngon. The mesh face indexes may be in any order.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshNgon">MeshNgon Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />