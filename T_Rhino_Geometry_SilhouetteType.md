# SilhouetteType Enumeration
 

Enumerates the different types of silhouettes and their origins.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum SilhouetteType
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration SilhouetteType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.None">**None**</td><td>0</td><td>None.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.Projecting">**Projecting**</td><td>1</td><td>Boundary of a region that projects to a curve. The view direction is tangent to the surface over the entire region.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.TangentProjects">**TangentProjects**</td><td>2</td><td>Tangent silhouette curve where the curve projects to a point (within tolerance). In this case side_fill[i] is meaningless so it's left unset.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.Tangent">**Tangent**</td><td>4</td><td>Tangent silhouette curve. The view direction is tangent to the surface along the curve.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.Crease">**Crease**</td><td>8</td><td>Crease on geometry that is a silhouette.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.Boundary">**Boundary**</td><td>16</td><td>Boundary of geometry is always a silhouette.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.NonSilhouetteCrease">**NonSilhouetteCrease**</td><td>256</td><td>A non-silhouette crease, meaning both sides are visible.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.NonSilhouetteTangent">**NonSilhouetteTangent**</td><td>512</td><td>A non-silhouette tangent edge that is not a crease.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.NonSilhouetteSeam">**NonSilhouetteSeam**</td><td>1024</td><td>A non-silhouette surface seam.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.SectionCut">**SectionCut**</td><td>4096</td><td>Intersection with a clipping plane.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.MiscellaneousFeature">**MiscellaneousFeature**</td><td>8192</td><td>Miscellaneous curve feature.</td></tr><tr><td /><td target="F:Rhino.Geometry.SilhouetteType.DraftCurve">**DraftCurve**</td><td>32768</td><td>Draft curve is a curve of constant draft angle.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />