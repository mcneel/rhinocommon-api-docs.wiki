# SubDVertexAccess.RemoveVertexAndConnections Method (Int32)
 

Removes a vertex from the subD. All connected parts are removed, too.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool RemoveVertexAndConnections(
	int vertexIndex
)
```

**VB**<br />
``` VB
Public Function RemoveVertexAndConnections ( 
	vertexIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>vertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A vertex. If null, no vertices are removed and the method succeeds.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the method succeeds; false otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_SubDVertexAccess">SubDVertexAccess Class</a><br /><a href="Overload_Rhino_Geometry_Collections_SubDVertexAccess_RemoveVertexAndConnections">RemoveVertexAndConnections Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />