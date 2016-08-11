# SelectionMethod Enumeration
 

Defines enumerated values for several kinds of selection methods.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum SelectionMethod
```

**VB**<br />
``` VB
Public Enumeration SelectionMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.SelectionMethod.Other">**Other**</td><td>0</td><td>Selected by non-mouse method (SelAll, etc.)</td></tr><tr><td /><td target="F:Rhino.DocObjects.SelectionMethod.MousePick">**MousePick**</td><td>1</td><td>Selected by a mouse click on the object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.SelectionMethod.WindowBox">**WindowBox**</td><td>2</td><td>Selected by a mouse selection window box. Window selection indicates the object is completely contained by the selection rectangle.</td></tr><tr><td /><td target="F:Rhino.DocObjects.SelectionMethod.CrossingBox">**CrossingBox**</td><td>3</td><td>Selected by a mouse selection crossing box. A crossing selection indicates the object intersects with the selection rectangle.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />