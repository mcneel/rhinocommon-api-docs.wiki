# BrepVertexList.AddPointOnFace Method 
 

Adds a new point on face to the brep

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepVertex AddPointOnFace(
	BrepFace face,
	double s,
	double t
)
```

**VB**<br />
``` VB
Public Function AddPointOnFace ( 
	face As BrepFace,
	s As Double,
	t As Double
) As BrepVertex
```


#### Parameters
&nbsp;<dl><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />face that vertex lies on</dd><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />surface parameters</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />surface parameters</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepVertex">BrepVertex</a><br />new vertex that represents the point on face

## Remarks
If a vertex is a point on a face, then brep.Edges[m_ei] will be an edge with no 3d curve. This edge will have a single trim with type ON_BrepTrim::ptonsrf. There will be a loop containing this single trim.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepVertexList">BrepVertexList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />