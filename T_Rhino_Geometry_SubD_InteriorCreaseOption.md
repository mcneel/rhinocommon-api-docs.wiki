# SubD.InteriorCreaseOption Enumeration
 

Defines how interior creases are treated.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum InteriorCreaseOption
```

**VB**<br />
``` VB
Public Enumeration InteriorCreaseOption
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.SubD.InteriorCreaseOption.Unset">**Unset**</td><td>0</td><td>The interior creases option is not defined.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.InteriorCreaseOption.None">**None**</td><td>1</td><td>No interior creases.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.InteriorCreaseOption.AtMeshCrease">**AtMeshCrease**</td><td>2</td><td>An interior subd crease will appear along coincident mesh edges where the angle between coindident vertex normals >= MinimumCreaseAngleRadians().</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.InteriorCreaseOption.AtMeshEdge">**AtMeshEdge**</td><td>3</td><td>An interior subd crease will appear all coincident mesh edges. Input mesh vertex normals are ignored.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />