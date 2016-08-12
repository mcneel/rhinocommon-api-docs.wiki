# SubD.SubDVertexTag Enumeration
 

SubD::VertexTag identifies the type of subdivision vertex. Different tags use different subdivision algorithms to determine where the subdivision point and limit point are located. There are toplological constraints that restrict which tags can be assigned.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum SubDVertexTag
```

**VB**<br />
``` VB
Public Enumeration SubDVertexTag
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDVertexTag.Unset">**Unset**</td><td>0</td><td>Not a valid vertex tag and the default value for ON_SubDVertex::m_vertex_tag. This encourages developers to thoughtfully initialize ON_SubDVertex::m_vertex_tag.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDVertexTag.Smooth">**Smooth**</td><td>1</td><td>Must be an interior vertex. All edges ending at a smooth vertex must be tagged as ON_SubD::EdgeTag::Smooth.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDVertexTag.Crease">**Crease**</td><td>2</td><td>Can be an iterior or a boundary vertex. Exactly two edges ending at a crease vertex must be tagged as ON_SubD::EdgeTag::Crease. All other edges ending at a crease must be tagged as tagON_SubD::EdgeTag::smooth.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDVertexTag.Corner">**Corner**</td><td>3</td><td>Can be an iterior, boundary or isolated vertex. The location of a corner vertex is fixed. The all subdivision points and the limit point are at the initial vertex location. The edges ending at a corner vertex can be smooth or crease edges.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDVertexTag.Dart">**Dart**</td><td>4</td><td>Must be an interior vertex. Exactly one edge ending at a dart vertex must be tagged as ON_SubD::EdgeTag::Smooth. All other edges ending at a dart vertex must be tagged as tagON_SubD::EdgeTag::smooth.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />