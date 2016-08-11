# CurveOffsetCornerStyle Enumeration
 

Defines enumerated values for all implemented corner styles in curve offsets.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum CurveOffsetCornerStyle
```

**VB**<br />
``` VB
Public Enumeration CurveOffsetCornerStyle
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.CurveOffsetCornerStyle.None">**None**</td><td>0</td><td>The dafault value.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveOffsetCornerStyle.Sharp">**Sharp**</td><td>1</td><td>Offsets and extends curves with a straight line until they intersect.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveOffsetCornerStyle.Round">**Round**</td><td>2</td><td>Offsets and fillets curves with an arc of radius equal to the offset distance.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveOffsetCornerStyle.Smooth">**Smooth**</td><td>3</td><td>Offsets and connects curves with a smooth (G1 continuity) curve.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveOffsetCornerStyle.Chamfer">**Chamfer**</td><td>4</td><td>Offsets and connects curves with a straight line between their endpoints.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />