# SubD.VertexFacetType Enumeration
 

Summarizes the number of edges in faces in the whole object.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum VertexFacetType
```

**VB**<br />
``` VB
Public Enumeration VertexFacetType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.SubD.VertexFacetType.Unset">**Unset**</td><td>0</td><td>Not a valid vertex face type.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.VertexFacetType.Tri">**Tri**</td><td>3</td><td>All faces are triangular.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.VertexFacetType.Quad">**Quad**</td><td>4</td><td>All faces are quads.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.VertexFacetType.Ngon">**Ngon**</td><td>5</td><td>Edge count of faces is constant and > 4.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.VertexFacetType.Mixed">**Mixed**</td><td>255</td><td>Edge count of faces is not constant.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />