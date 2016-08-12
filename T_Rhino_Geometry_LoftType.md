# LoftType Enumeration
 

Specifies enumerated constants for all supported loft types.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum LoftType
```

**VB**<br />
``` VB
Public Enumeration LoftType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.LoftType.Normal">**Normal**</td><td>0</td><td>Uses chord-length parameterization in the loft direction.</td></tr><tr><td /><td target="F:Rhino.Geometry.LoftType.Loose">**Loose**</td><td>1</td><td>The surface is allowed to move away from the original curves to make a smoother surface. The surface control points are created at the same locations as the control points of the loft input curves.</td></tr><tr><td /><td target="F:Rhino.Geometry.LoftType.Tight">**Tight**</td><td>2</td><td>The surface sticks closely to the original curves. Uses square root of chord-length parameterization in the loft direction.</td></tr><tr><td /><td target="F:Rhino.Geometry.LoftType.Straight">**Straight**</td><td>3</td><td>The sections between the curves are straight. This is also known as a ruled surface.</td></tr><tr><td /><td target="F:Rhino.Geometry.LoftType.Developable">**Developable**</td><td>4</td><td>Constructs a separate developable surface or polysurface from each pair of curves.</td></tr><tr><td /><td target="F:Rhino.Geometry.LoftType.Uniform">**Uniform**</td><td>5</td><td>Constructs a uniform loft. The object knot vectors will be uniform.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />