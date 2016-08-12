# Mesh.ExtendSelectionByEdgeRidge Method 
 

Suggests an extension of a selection set by using information related with topology and alignment.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int[] ExtendSelectionByEdgeRidge(
	int[] preselectedEdges,
	int newEdge,
	bool iterative = true
)
```

**VB**<br />
``` VB
Public Function ExtendSelectionByEdgeRidge ( 
	preselectedEdges As Integer(),
	newEdge As Integer,
	Optional iterative As Boolean = true
) As Integer()
```


#### Parameters
&nbsp;<dl><dt>preselectedEdges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />An array of edges that were already selected.</dd><dt>newEdge</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A new edge index.</dd><dt>iterative (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="iterative"/> documentation for "M:Rhino.Geometry.Mesh.ExtendSelectionByEdgeRidge(System.Int32[],System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />An array of edges that are in a visual relationship with newEdge.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If newEdge is less than 0 or larger than the topology edge count.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />