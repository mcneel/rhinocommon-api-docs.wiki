# GetBoxMode Enumeration
 

Enumerates all Box getter modes.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum GetBoxMode
```

**VB**<br />
``` VB
Public Enumeration GetBoxMode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Input.GetBoxMode.All">**All**</td><td>0</td><td>All modes are allowed.</td></tr><tr><td /><td target="F:Rhino.Input.GetBoxMode.Corner">**Corner**</td><td>1</td><td>The base rectangle is created by picking the two corner points.</td></tr><tr><td /><td target="F:Rhino.Input.GetBoxMode.ThreePoint">**ThreePoint**</td><td>2</td><td>The base rectangle is created by picking three points.</td></tr><tr><td /><td target="F:Rhino.Input.GetBoxMode.Vertical">**Vertical**</td><td>3</td><td>The base vertical rectangle is created by picking three points.</td></tr><tr><td /><td target="F:Rhino.Input.GetBoxMode.Center">**Center**</td><td>4</td><td>The base rectangle is created by picking a center point and a corner point.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_Input">Rhino.Input Namespace</a><br />