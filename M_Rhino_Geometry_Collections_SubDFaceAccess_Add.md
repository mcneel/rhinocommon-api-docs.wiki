# SubDFaceAccess.Add Method 
 

Adds a new edge to the end of the SubDEdgePtr list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public SubDFacePtr Add(
	SubDEdgePtr[] edges,
	bool[] directions
)
```

**VB**<br />
``` VB
Public Function Add ( 
	edges As SubDEdgePtr(),
	directions As Boolean()
) As SubDFacePtr
```


#### Parameters
&nbsp;<dl><dt>edges</dt><dd>Type: <a href="T_Rhino_Geometry_SubDEdgePtr">Rhino.Geometry.SubDEdgePtr</a>[]<br />An array of edges</dd><dt>directions</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a>[]<br />The direction each of these edges has, ralated to the face. True means that the edge is reversed compared to the counter-clockwise order of the face. 
This argument can be null. In this case, no edge is considered reversed.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_SubDFacePtr">SubDFacePtr</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Collections.SubDFaceAccess.Add(Rhino.Geometry.SubDEdgePtr[],System.Boolean[])"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If tag is unset or non-defined.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_SubDFaceAccess">SubDFaceAccess Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />