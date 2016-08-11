# Panels.IsPanelVisible Method (Type)
 

Check to see if a panel is currently visible, on Windows this means you can see the tab, it does not necessarily mean it is the current tab.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool IsPanelVisible(
	Type panelType
)
```

**VB**<br />
``` VB
Public Shared Function IsPanelVisible ( 
	panelType As Type
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>panelType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of panel to check for, this type must include a GUID attribute.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if panelType is non null and the tab is visible otherwise it returns false.

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="Overload_Rhino_UI_Panels_IsPanelVisible">IsPanelVisible Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />