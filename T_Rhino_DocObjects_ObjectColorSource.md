# ObjectColorSource Enumeration
 

Defines enumerated values for the source of display color of single objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ObjectColorSource
```

**VB**<br />
``` VB
Public Enumeration ObjectColorSource
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectColorSource.ColorFromLayer">**ColorFromLayer**</td><td>0</td><td>use color assigned to layer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectColorSource.ColorFromObject">**ColorFromObject**</td><td>1</td><td>use color assigned to object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectColorSource.ColorFromMaterial">**ColorFromMaterial**</td><td>2</td><td>use diffuse render material color.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectColorSource.ColorFromParent">**ColorFromParent**</td><td>3</td><td>for objects with parents (like objects in instance references, use parent linetype) if no parent, treat as color_from_layer.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />