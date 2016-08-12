# EdgeAdjacency Enumeration
 

Enumerates all possible Topological Edge adjacency types.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum EdgeAdjacency
```

**VB**<br />
``` VB
Public Enumeration EdgeAdjacency
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.EdgeAdjacency.None">**None**</td><td>0</td><td>Edge is not used by any faces and is therefore superfluous.</td></tr><tr><td /><td target="F:Rhino.Geometry.EdgeAdjacency.Naked">**Naked**</td><td>1</td><td>Edge is used by a single face.</td></tr><tr><td /><td target="F:Rhino.Geometry.EdgeAdjacency.Interior">**Interior**</td><td>2</td><td>Edge is used by two adjacent faces.</td></tr><tr><td /><td target="F:Rhino.Geometry.EdgeAdjacency.NonManifold">**NonManifold**</td><td>3</td><td>Edge is used by three or more adjacent faces.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />