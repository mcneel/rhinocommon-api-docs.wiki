# PlaneCircleIntersection Enumeration
 

Represents all possible cases of a Plane|Circle intersection event.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum PlaneCircleIntersection
```

**VB**<br />
``` VB
Public Enumeration PlaneCircleIntersection
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.Intersect.PlaneCircleIntersection.None">**None**</td><td>0</td><td>No intersections. Either because radius is too small or because circle plane is parallel but not coincident with the intersection plane.</td></tr><tr><td /><td target="F:Rhino.Geometry.Intersect.PlaneCircleIntersection.Tangent">**Tangent**</td><td>1</td><td>Tangent (one point) intersection.</td></tr><tr><td /><td target="F:Rhino.Geometry.Intersect.PlaneCircleIntersection.Secant">**Secant**</td><td>2</td><td>Secant (two point) intersection.</td></tr><tr><td /><td target="F:Rhino.Geometry.Intersect.PlaneCircleIntersection.Parallel">**Parallel**</td><td>3</td><td>Circle and plane are planar but not coincident. Parallel indicates no intersection took place.</td></tr><tr><td /><td target="F:Rhino.Geometry.Intersect.PlaneCircleIntersection.Coincident">**Coincident**</td><td>4</td><td>Circle and plane are co-planar, they intersect everywhere.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />