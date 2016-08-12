# MeshFaceList.Insert Method 
 

Inserts a mesh face at a defined index in this list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Insert(
	int index,
	MeshFace face
)
```

**VB**<br />
``` VB
Public Sub Insert ( 
	index As Integer,
	face As MeshFace
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An index.</dd><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_MeshFace">Rhino.Geometry.MeshFace</a><br />A face.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If index is negative or >= Count.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_MeshFaceList">MeshFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />