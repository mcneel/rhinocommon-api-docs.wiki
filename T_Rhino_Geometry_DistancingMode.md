# DistancingMode Enumeration
 

Defines how offset and similar operations should work.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum DistancingMode
```

**VB**<br />
``` VB
Public Enumeration DistancingMode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.DistancingMode.Undefined">**Undefined**</td><td>0</td><td>Nothing is defined. This serves as null.</td></tr><tr><td /><td target="F:Rhino.Geometry.DistancingMode.Linear">**Linear**</td><td>1</td><td>When geometrically possible, offsets with a linear distance.</td></tr><tr><td /><td target="F:Rhino.Geometry.DistancingMode.LinearFromEnd">**LinearFromEnd**</td><td>2</td><td>When geometrically possible and an opposite side exists, offsets with a linear distance from that side.</td></tr><tr><td /><td target="F:Rhino.Geometry.DistancingMode.Ratio">**Ratio**</td><td>3</td><td>When geometrically possible, uses a percentage of respective neighbours to compute offsets.</td></tr><tr><td /><td target="F:Rhino.Geometry.DistancingMode.RatioFromEnd">**RatioFromEnd**</td><td>4</td><td>When geometrically possible and an opposite side exists, uses a percentage of respective neighbours to compute offsets.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />