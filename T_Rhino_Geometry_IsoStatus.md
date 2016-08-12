# IsoStatus Enumeration
 

Defines enumerated values for isoparametric curve direction on a surface, such as X or Y, and curve sides, such as North or West boundary. 
Note: odd values are all x-constant; even values > 0 are all y-constant.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum IsoStatus
```

**VB**<br />
``` VB
Public Enumeration IsoStatus
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.None">**None**</td><td>0</td><td>curve is not an isoparameteric curve.</td></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.X">**X**</td><td>1</td><td>curve is a "x" = constant (vertical) isoparametric curve in the interior of the surface's domain.</td></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.Y">**Y**</td><td>2</td><td>curve is a "y" = constant (horizontal) isoparametric curve in the interior of the surface's domain.</td></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.West">**West**</td><td>3</td><td>curve is a "x" = constant isoparametric curve along the west side of the surface's domain.</td></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.South">**South**</td><td>4</td><td>curve is a "y" = constant isoparametric curve along the south side of the surface's domain.</td></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.East">**East**</td><td>5</td><td>curve is a "x" = constant isoparametric curve along the east side of the surface's domain.</td></tr><tr><td /><td target="F:Rhino.Geometry.IsoStatus.North">**North**</td><td>6</td><td>curve is a "y" = constant isoparametric curve along the north side of the surface's domain.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />