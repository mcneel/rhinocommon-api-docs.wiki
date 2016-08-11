# Panels.OnClosePanel Method 
 

Call this method to raise the Closed event

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void OnClosePanel(
	Guid panelId,
	uint documentSerialNumber
)
```

**VB**<br />
``` VB
Public Shared Sub OnClosePanel ( 
	panelId As Guid,
	documentSerialNumber As UInteger
)
```


#### Parameters
&nbsp;<dl><dt>panelId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Panel identifier.</dd><dt>documentSerialNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The document associated with the closed panel.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />