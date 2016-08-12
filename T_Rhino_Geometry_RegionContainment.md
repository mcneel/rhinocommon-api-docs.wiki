# RegionContainment Enumeration
 

Defines enumerated values for closed curve/closed curve relationships.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum RegionContainment
```

**VB**<br />
``` VB
Public Enumeration RegionContainment
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.RegionContainment.Disjoint">**Disjoint**</td><td>0</td><td>There is no common area between the two regions.</td></tr><tr><td /><td target="F:Rhino.Geometry.RegionContainment.MutualIntersection">**MutualIntersection**</td><td>1</td><td>The two curves intersect. There is therefore no full containment relationship either way.</td></tr><tr><td /><td target="F:Rhino.Geometry.RegionContainment.AInsideB">**AInsideB**</td><td>2</td><td>Region bounded by curveA (first curve) is inside of curveB (second curve).</td></tr><tr><td /><td target="F:Rhino.Geometry.RegionContainment.BInsideA">**BInsideA**</td><td>3</td><td>Region bounded by curveB (second curve) is inside of curveA (first curve).</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />