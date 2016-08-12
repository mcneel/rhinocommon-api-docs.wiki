# SubDVertexAccess.AddVertices Method (SubD.SubDVertexTag, IEnumerable(Point3d))
 

Adds a series of new vertices to the end of the vertex list. 
This overload accepts double-precision points.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void AddVertices(
	SubD.SubDVertexTag tag,
	IEnumerable<Point3d> vertices
)
```

**VB**<br />
``` VB
Public Sub AddVertices ( 
	tag As SubD.SubDVertexTag,
	vertices As IEnumerable(Of Point3d)
)
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="T_Rhino_Geometry_SubD_SubDVertexTag">Rhino.Geometry.SubD.SubDVertexTag</a><br />The type of vertex tag, such as smooth or corner.</dd><dt>vertices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable set of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If tag is unset or non-defined.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_SubDVertexAccess">SubDVertexAccess Class</a><br /><a href="Overload_Rhino_Geometry_Collections_SubDVertexAccess_AddVertices">AddVertices Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />