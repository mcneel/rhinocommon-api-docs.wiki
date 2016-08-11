# Dialogs.ShowMessage Method (String, String, ShowMessageButton, ShowMessageIcon)
 

Same as System.Windows.Forms.MessageBox.Show but using a message box tailored to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static ShowMessageResult ShowMessage(
	string message,
	string title,
	ShowMessageButton buttons,
	ShowMessageIcon icon
)
```

**VB**<br />
``` VB
Public Shared Function ShowMessage ( 
	message As String,
	title As String,
	buttons As ShowMessageButton,
	icon As ShowMessageIcon
) As ShowMessageResult
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message box text content.</dd><dt>title</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message box title text.</dd><dt>buttons</dt><dd>Type: <a href="T_Rhino_UI_ShowMessageButton">Rhino.UI.ShowMessageButton</a><br />Which buttons to display in the message box.</dd><dt>icon</dt><dd>Type: <a href="T_Rhino_UI_ShowMessageIcon">Rhino.UI.ShowMessageIcon</a><br />Which icon to display in the message box.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_UI_ShowMessageResult">ShowMessageResult</a><br />One of the ShowMessageBoxResult values.

## See Also


#### Reference
<a href="T_Rhino_UI_Dialogs">Dialogs Class</a><br /><a href="Overload_Rhino_UI_Dialogs_ShowMessage">ShowMessage Overload</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />