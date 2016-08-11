# Panels.ClosePanel Method (Guid)
 

Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void ClosePanel(
	Guid panelId
)
```

**VB**<br />
``` VB
Public Shared Sub ClosePanel ( 
	panelId As Guid
)
```


#### Parameters
&nbsp;<dl><dt>panelId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Class type Id of the panel to close.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="Overload_Rhino_UI_Panels_ClosePanel">ClosePanel Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />