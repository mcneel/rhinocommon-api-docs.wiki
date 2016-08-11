# Panels.ClosePanel Method (Type)
 

Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void ClosePanel(
	Type panelType
)
```

**VB**<br />
``` VB
Public Shared Sub ClosePanel ( 
	panelType As Type
)
```


#### Parameters
&nbsp;<dl><dt>panelType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Class type of the panel to close.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="Overload_Rhino_UI_Panels_ClosePanel">ClosePanel Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />