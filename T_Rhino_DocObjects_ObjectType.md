# ObjectType Enumeration
 

Defines binary mask values for each object type that can be found in a document.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ObjectType
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration ObjectType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.None">**None**</td><td>0</td><td>Nothing.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Point">**Point**</td><td>1</td><td>A point.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.PointSet">**PointSet**</td><td>2</td><td>A point set or cloud.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Curve">**Curve**</td><td>4</td><td>A curve.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Surface">**Surface**</td><td>8</td><td>A surface.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Brep">**Brep**</td><td>16</td><td>A brep.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Mesh">**Mesh**</td><td>32</td><td>A mesh.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Light">**Light**</td><td>256</td><td>A rendering light.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Annotation">**Annotation**</td><td>512</td><td>An annotation.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.InstanceDefinition">**InstanceDefinition**</td><td>2048</td><td>A block definition.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.InstanceReference">**InstanceReference**</td><td>4096</td><td>A block reference.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.TextDot">**TextDot**</td><td>8192</td><td>A text dot.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Grip">**Grip**</td><td>16384</td><td>Selection filter value - not a real object type.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Detail">**Detail**</td><td>32768</td><td>A detail.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Hatch">**Hatch**</td><td>65536</td><td>A hatch.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.MorphControl">**MorphControl**</td><td>131072</td><td>A morph control.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.BrepLoop">**BrepLoop**</td><td>524288</td><td>A brep loop.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.PolysrfFilter">**PolysrfFilter**</td><td>2097152</td><td>Selection filter value - not a real object type.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.EdgeFilter">**EdgeFilter**</td><td>4194304</td><td>Selection filter value - not a real object type.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.PolyedgeFilter">**PolyedgeFilter**</td><td>8388608</td><td>Selection filter value - not a real object type.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.MeshVertex">**MeshVertex**</td><td>16777216</td><td>A mesh vertex.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.MeshEdge">**MeshEdge**</td><td>33554432</td><td>A mesh edge.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.MeshFace">**MeshFace**</td><td>67108864</td><td>A mesh face.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Cage">**Cage**</td><td>134217728</td><td>A cage.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Phantom">**Phantom**</td><td>268435456</td><td>A phantom object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.ClipPlane">**ClipPlane**</td><td>536870912</td><td>A clipping plane.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.Extrusion">**Extrusion**</td><td>1073741824</td><td>An extrusion.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectType.AnyObject">**AnyObject**</td><td>4294967295</td><td>All bits set.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />