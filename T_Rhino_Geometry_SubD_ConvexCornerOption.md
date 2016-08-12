# SubD.ConvexCornerOption Enumeration
 

Defines how convex corners are treated.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum ConvexCornerOption
```

**VB**<br />
``` VB
Public Enumeration ConvexCornerOption
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.SubD.ConvexCornerOption.Unset">**Unset**</td><td>0</td><td>The option is not set.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.ConvexCornerOption.None">**None**</td><td>1</td><td>No convex coners.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.ConvexCornerOption.AtMeshCorner">**AtMeshCorner**</td><td>2</td><td>A convext subd corner will appear at input mesh/ boundary vertices where the corner angle <= MaximumConvexCornerAngleRadians() and the number of edges the end at the vertex is <= MaximumConvexCornerEdgeCount().</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />