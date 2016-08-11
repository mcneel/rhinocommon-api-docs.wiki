# Panels.IsPanelVisible Method (Guid)
 

Check to see if a panel is currently visible, on Windows this means you can see the tab, it does not necessarily mean it is the current tab.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool IsPanelVisible(
	Guid panelId
)
```

**VB**<br />
``` VB
Public Shared Function IsPanelVisible ( 
	panelId As Guid
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>panelId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Class Id for the panel to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the tab is visible otherwise it returns false.

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="Overload_Rhino_UI_Panels_IsPanelVisible">IsPanelVisible Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />