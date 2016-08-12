# CurveBlend.EndType Enumeration
 

Describes the kind of connection to the target geometry that a CurveBlend has at its ends.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum EndType
```

**VB**<br />
``` VB
Public Enumeration EndType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.CurveBlend.EndType.Unset">**Unset**</td><td>0</td><td>No type has been set.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveBlend.EndType.Point">**Point**</td><td>1</td><td>The blend connects to a 3d point location with position continuity.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveBlend.EndType.Curve">**Curve**</td><td>2</td><td>The blend connects to a curve. Continuity and location on the curve are described in m_continuity, m_curve_t and m_bFlip.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveBlend.EndType.Face">**Face**</td><td>3</td><td>The curve connects to the edge of a surface. Continuity and location on the surface edge are described by m_continuity, m_trim_t and m_edge_angle.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />