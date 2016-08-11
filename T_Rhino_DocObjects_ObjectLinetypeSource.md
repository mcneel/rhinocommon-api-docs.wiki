# ObjectLinetypeSource Enumeration
 

Defines enumerated values for the source of linetype of single objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ObjectLinetypeSource
```

**VB**<br />
``` VB
Public Enumeration ObjectLinetypeSource
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectLinetypeSource.LinetypeFromLayer">**LinetypeFromLayer**</td><td>0</td><td>use line style assigned to layer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectLinetypeSource.LinetypeFromObject">**LinetypeFromObject**</td><td>1</td><td>use line style assigned to object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectLinetypeSource.LinetypeFromParent">**LinetypeFromParent**</td><td>3</td><td>for objects with parents (like objects in instance references, use parent linetype) if not parent, treat as linetype_from_layer.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />