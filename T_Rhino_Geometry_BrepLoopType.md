# BrepLoopType Enumeration
 

Each brep loop has a defined type, e.g. outer, inner or point on surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum BrepLoopType
```

**VB**<br />
``` VB
Public Enumeration BrepLoopType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.BrepLoopType.Unknown">**Unknown**</td><td>0</td><td>Unknown loop type.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepLoopType.Outer">**Outer**</td><td>1</td><td>2d loop curves form a simple closed curve with a counterclockwise orientation.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepLoopType.Inner">**Inner**</td><td>2</td><td>2d loop curves form a simple closed curve with a clockwise orientation.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepLoopType.Slit">**Slit**</td><td>3</td><td>Always closed - used internally during splitting operations.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepLoopType.CurveOnSurface">**CurveOnSurface**</td><td>4</td><td>"loop" is a curveonsrf made from a single (open or closed) trim that has type TrimType.CurveOnSurface.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepLoopType.PointOnSurface">**PointOnSurface**</td><td>5</td><td>"loop" is a PointOnSurface made from a single trim that has type TrimType.PointOnSurface.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />