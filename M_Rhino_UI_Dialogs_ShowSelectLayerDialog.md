# Dialogs.ShowSelectLayerDialog Method 
 

Displays Rhino's single layer selection dialog.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool ShowSelectLayerDialog(
	ref int layerIndex,
	string dialogTitle,
	bool showNewLayerButton,
	bool showSetCurrentButton,
	ref bool initialSetCurrentState
)
```

**VB**<br />
``` VB
Public Shared Function ShowSelectLayerDialog ( 
	ByRef layerIndex As Integer,
	dialogTitle As String,
	showNewLayerButton As Boolean,
	showSetCurrentButton As Boolean,
	ByRef initialSetCurrentState As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>layerIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Initial layer for the dialog, and will receive selected layer if function returns DialogResult.OK.</dd><dt>dialogTitle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dialog title.</dd><dt>showNewLayerButton</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the new layer button will be visible.</dd><dt>showSetCurrentButton</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the set current button will be visible.</dd><dt>initialSetCurrentState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the current state will be initially set.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the dialog was closed with the OK button. False if the dialog was closed with escape.

## See Also


#### Reference
<a href="T_Rhino_UI_Dialogs">Dialogs Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />