# PointContainment Enumeration
 

Defines enumerated values for closed curve/point spatial relationships.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum PointContainment
```

**VB**<br />
``` VB
Public Enumeration PointContainment
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.PointContainment.Unset">**Unset**</td><td>0</td><td>Relation is meaningless.</td></tr><tr><td /><td target="F:Rhino.Geometry.PointContainment.Inside">**Inside**</td><td>1</td><td>Point is on the interior of the region implied by the closed curve.</td></tr><tr><td /><td target="F:Rhino.Geometry.PointContainment.Outside">**Outside**</td><td>2</td><td>Point is on the exterior of the region implied by the closed curve.</td></tr><tr><td /><td target="F:Rhino.Geometry.PointContainment.Coincident">**Coincident**</td><td>3</td><td>Point is coincident with the curve and therefor neither inside not outside.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />