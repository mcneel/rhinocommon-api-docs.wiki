# BrepFaceList.AddRuledFace Method 
 

Add a new face to the brep whose surface geometry is a ruled surface between two edges.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepFace AddRuledFace(
	BrepEdge edgeA,
	bool revEdgeA,
	BrepEdge edgeB,
	bool revEdgeB
)
```

**VB**<br />
``` VB
Public Function AddRuledFace ( 
	edgeA As BrepEdge,
	revEdgeA As Boolean,
	edgeB As BrepEdge,
	revEdgeB As Boolean
) As BrepFace
```


#### Parameters
&nbsp;<dl><dt>edgeA</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />The south side of the face's surface will run along edgeA.</dd><dt>revEdgeA</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the new face's outer boundary orientation along edgeA is opposite the orientation of edgeA.</dd><dt>edgeB</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />The north side of the face's surface will run along edgeA</dd><dt>revEdgeB</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the new face's outer boundary orientation along edgeB is opposite the orientation of edgeB</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepFace">BrepFace</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Collections.BrepFaceList.AddRuledFace(Rhino.Geometry.BrepEdge,System.Boolean,Rhino.Geometry.BrepEdge,System.Boolean)"\]

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />