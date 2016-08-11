# Dialogs.ShowColorDialog Method (Color, Boolean, String)
 

Display Rhino's color selection dialog.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool ShowColorDialog(
	ref Color color,
	bool includeButtonColors,
	string dialogTitle
)
```

**VB**<br />
``` VB
Public Shared Function ShowColorDialog ( 
	ByRef color As Color,
	includeButtonColors As Boolean,
	dialogTitle As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />[in/out] Default color for dialog, and will receive new color if function returns true.</dd><dt>includeButtonColors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Display button face and text options at top of named color list.</dd><dt>dialogTitle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The title of the dialog.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the color changed. false if the color has not changed or the user pressed cancel.

## See Also


#### Reference
<a href="T_Rhino_UI_Dialogs">Dialogs Class</a><br /><a href="Overload_Rhino_UI_Dialogs_ShowColorDialog">ShowColorDialog Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />