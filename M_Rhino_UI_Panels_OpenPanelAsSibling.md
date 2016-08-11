# Panels.OpenPanelAsSibling Method 
 

In Mac Rhino this will currently just call OpenPanel, in Windows Rhino this will look for a dock bar which contains the sibling panel and add this panel to that dock bar as necessary, if the panel was in another dock bar it will be moved to this dock bar.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool OpenPanelAsSibling(
	Guid panelId,
	Guid siblingPanelId
)
```

**VB**<br />
``` VB
Public Shared Function OpenPanelAsSibling ( 
	panelId As Guid,
	siblingPanelId As Guid
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>panelId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The class Id of the panel type to open.</dd><dt>siblingPanelId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The class Id of the sibling panel.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the panel was successfully opened.

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />