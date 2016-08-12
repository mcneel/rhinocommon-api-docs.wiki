# SubDVertexAccess.Add Method (SubD.SubDVertexTag, Double, Double, Double)
 

Adds a new vertex to the end of the Vertex list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public SubDVertexPtr Add(
	SubD.SubDVertexTag tag,
	double x,
	double y,
	double z
)
```

**VB**<br />
``` VB
Public Function Add ( 
	tag As SubD.SubDVertexTag,
	x As Double,
	y As Double,
	z As Double
) As SubDVertexPtr
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="T_Rhino_Geometry_SubD_SubDVertexTag">Rhino.Geometry.SubD.SubDVertexTag</a><br />The type of vertex tag, such as smooth or corner.</dd><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />X component of new vertex coordinate.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Y component of new vertex coordinate.</dd><dt>z</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Z component of new vertex coordinate.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_SubDVertexPtr">SubDVertexPtr</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Collections.SubDVertexAccess.Add(Rhino.Geometry.SubD.SubDVertexTag,System.Double,System.Double,System.Double)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If tag is unset or non-defined.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_SubDVertexAccess">SubDVertexAccess Class</a><br /><a href="Overload_Rhino_Geometry_Collections_SubDVertexAccess_Add">Add Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />