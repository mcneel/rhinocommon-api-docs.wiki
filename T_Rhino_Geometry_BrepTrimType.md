# BrepTrimType Enumeration
 

Each brep trim has a defined type.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum BrepTrimType
```

**VB**<br />
``` VB
Public Enumeration BrepTrimType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.Unknown">**Unknown**</td><td>0</td><td>Unknown type</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.Boundary">**Boundary**</td><td>1</td><td>Trim is connected to an edge, is part of an outer, inner or slit loop, and is the only trim connected to the edge.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.Mated">**Mated**</td><td>2</td><td>Trim is connected to an edge, is part of an outer, inner or slit loop, no other trim from the same loop is connected to the edge, and at least one trim from a different loop is connected to the edge.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.Seam">**Seam**</td><td>3</td><td>trim is connected to an edge, is part of an outer, inner or slit loop, and one other trim from the same loop is connected to the edge. (There can be other mated trims that are also connected to the edge. For example, the non-mainfold edge that results when a surface edge lies in the middle of another surface.) Non-mainfold "cuts" have seam trims too.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.Singular">**Singular**</td><td>4</td><td>Trim is part of an outer loop, the trim's 2d curve runs along the singular side of a surface, and the trim is NOT connected to an edge. (There is no 3d edge because the surface side is singular.)</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.CurveOnSurface">**CurveOnSurface**</td><td>5</td><td>Trim is connected to an edge, is the only trim in a crfonsrf loop, and is the only trim connected to the edge.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.PointOnSurface">**PointOnSurface**</td><td>6</td><td>Trim is a point on a surface, trim.m_pbox is records surface parameters, and is the only trim in a ptonsrf loop. This trim is not connected to an edge and has no 2d curve.</td></tr><tr><td /><td target="F:Rhino.Geometry.BrepTrimType.Slit">**Slit**</td><td>7</td><td /></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />