# CurveKnotStyle Enumeration
 

Defines enumerated values for knot spacing styles in interpolated curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum CurveKnotStyle
```

**VB**<br />
``` VB
Public Enumeration CurveKnotStyle
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.CurveKnotStyle.Uniform">**Uniform**</td><td>0</td><td>Parameter spacing between consecutive knots is 1.0.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveKnotStyle.Chord">**Chord**</td><td>1</td><td>Chord length spacing, requires degree=3 with CV1 and CVn1 specified.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveKnotStyle.ChordSquareRoot">**ChordSquareRoot**</td><td>2</td><td>Square root of chord length, requires degree=3 with CV1 and CVn1 specified.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveKnotStyle.UniformPeriodic">**UniformPeriodic**</td><td>3</td><td>Periodic with uniform spacing.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveKnotStyle.ChordPeriodic">**ChordPeriodic**</td><td>4</td><td>Periodic with chord length spacing.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveKnotStyle.ChordSquareRootPeriodic">**ChordSquareRootPeriodic**</td><td>5</td><td>Periodic with square roor of chord length spacing.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />