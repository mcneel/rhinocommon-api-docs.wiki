# ObjectMaterialSource Enumeration
 

Defines enumerated values for the source of material of single objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ObjectMaterialSource
```

**VB**<br />
``` VB
Public Enumeration ObjectMaterialSource
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMaterialSource.MaterialFromLayer">**MaterialFromLayer**</td><td>0</td><td>use material assigned to layer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMaterialSource.MaterialFromObject">**MaterialFromObject**</td><td>1</td><td>use material assigned to object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectMaterialSource.MaterialFromParent">**MaterialFromParent**</td><td>3</td><td>for objects with parents, like definition geometry in instance references and faces in polysurfaces, this value indicates the material definition should come from the parent. If the object does not have an obvious "parent", then treat it the same as material_from_layer.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />