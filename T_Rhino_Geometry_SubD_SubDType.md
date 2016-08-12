# SubD.SubDType Enumeration
 

Subdivision algorithm.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum SubDType
```

**VB**<br />
``` VB
Public Enumeration SubDType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDType.Unset">**Unset**</td><td>0</td><td>Not a valid subdivision type.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDType.TriLoopWarren">**TriLoopWarren**</td><td>3</td><td>Built-in Loop-Warren triangle with Bernstein-Levin-Zorin creases and darts.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDType.QuadCatmullClark">**QuadCatmullClark**</td><td>4</td><td>Built-in Catmull-Clark quad with Bernstein-Levin-Zorin creases and darts.</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDType.CustomTri">**CustomTri**</td><td>5</td><td>Custom triangle face algorithm. (Not built-in. Provided for use by 3rd party developers.)</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDType.CustomQuad">**CustomQuad**</td><td>6</td><td>Custom quad facet algorithm. (Not built-in. Provided for use by 3rd party developers.)</td></tr><tr><td /><td target="F:Rhino.Geometry.SubD.SubDType.Custom">**Custom**</td><td>7</td><td>Custom algorithm. (Not built-in. Provided for use by 3rd party developers.)</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />