# Panels.PanelDockBar Method (Guid)
 

Will always return Guid.Emty in Mac Rhino. In Windows Rhino it will look for the dock bar which contains the specified panel class Id and return the dock bar Id.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Guid PanelDockBar(
	Guid panelId
)
```

**VB**<br />
``` VB
Public Shared Function PanelDockBar ( 
	panelId As Guid
) As Guid
```


#### Parameters
&nbsp;<dl><dt>panelId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Panel class Id for of the panel to look for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />Always returns Guid.Empty on Mac Rhino. On Windows Rhino it will return the Id for the dock bar which host the specified panel or Guid.Empty if the panel is not currently visible.

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="Overload_Rhino_UI_Panels_PanelDockBar">PanelDockBar Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />