# CurveExtensionStyle Enumeration
 

Defines enumerated values for styles to use during curve extension, such as "Line", "Arc" or "Smooth".

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum CurveExtensionStyle
```

**VB**<br />
``` VB
Public Enumeration CurveExtensionStyle
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.CurveExtensionStyle.Line">**Line**</td><td>0</td><td>Curve ends will be propagated linearly according to tangents.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveExtensionStyle.Arc">**Arc**</td><td>1</td><td>Curve ends will be propagated arc-wise according to curvature.</td></tr><tr><td /><td target="F:Rhino.Geometry.CurveExtensionStyle.Smooth">**Smooth**</td><td>2</td><td>Curve ends will be propagated smoothly according to curvature.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />