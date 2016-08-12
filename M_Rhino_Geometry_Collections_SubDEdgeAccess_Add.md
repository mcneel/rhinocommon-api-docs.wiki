# SubDEdgeAccess.Add Method 
 

Adds a new edge to the end of the SubDEdgePtr list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public SubDEdgePtr Add(
	SubD.SubDEdgeTag tag,
	SubDVertexPtr v0,
	SubDVertexPtr v1
)
```

**VB**<br />
``` VB
Public Function Add ( 
	tag As SubD.SubDEdgeTag,
	v0 As SubDVertexPtr,
	v1 As SubDVertexPtr
) As SubDEdgePtr
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="T_Rhino_Geometry_SubD_SubDEdgeTag">Rhino.Geometry.SubD.SubDEdgeTag</a><br />The type of edge tag, such as smooth or corner.</dd><dt>v0</dt><dd>Type: <a href="T_Rhino_Geometry_SubDVertexPtr">Rhino.Geometry.SubDVertexPtr</a><br />First vertex.</dd><dt>v1</dt><dd>Type: <a href="T_Rhino_Geometry_SubDVertexPtr">Rhino.Geometry.SubDVertexPtr</a><br />Second vertex.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_SubDEdgePtr">SubDEdgePtr</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Collections.SubDEdgeAccess.Add(Rhino.Geometry.SubD.SubDEdgeTag,Rhino.Geometry.SubDVertexPtr,Rhino.Geometry.SubDVertexPtr)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If tag is unset or non-defined.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_SubDEdgeAccess">SubDEdgeAccess Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />