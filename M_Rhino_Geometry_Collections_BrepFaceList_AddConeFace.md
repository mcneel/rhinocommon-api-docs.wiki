# BrepFaceList.AddConeFace Method 
 

Add a new face to the brep whose surface geometry is a ruled cone with the edge as the base and the vertex as the apex point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepFace AddConeFace(
	BrepVertex vertex,
	BrepEdge edge,
	bool revEdge
)
```

**VB**<br />
``` VB
Public Function AddConeFace ( 
	vertex As BrepVertex,
	edge As BrepEdge,
	revEdge As Boolean
) As BrepFace
```


#### Parameters
&nbsp;<dl><dt>vertex</dt><dd>Type: <a href="T_Rhino_Geometry_BrepVertex">Rhino.Geometry.BrepVertex</a><br />The apex of the cone will be at this vertex. The north side of the surface's parameter space will be a singular point at the vertex.</dd><dt>edge</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />The south side of the face's surface will run along this edge.</dd><dt>revEdge</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the new face's outer boundary orientation along the edge is opposite the orientation of edge.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepFace">BrepFace</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Collections.BrepFaceList.AddConeFace(Rhino.Geometry.BrepVertex,Rhino.Geometry.BrepEdge,System.Boolean)"\]

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />