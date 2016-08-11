# ViewTable.FlashObjects Method 
 

Cause objects selection state to change momentarily so the object appears to flash on the screen.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void FlashObjects(
	IEnumerable<RhinoObject> list,
	bool useSelectionColor
)
```

**VB**<br />
``` VB
Public Sub FlashObjects ( 
	list As IEnumerable(Of RhinoObject),
	useSelectionColor As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>)<br />An array, a list or any enumerable set of Rhino objects.</dd><dt>useSelectionColor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, flash between object color and selection color. If false, flash between visible and invisible.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ViewTable">ViewTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />