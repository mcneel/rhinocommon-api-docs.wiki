# Dialogs.ShowCheckListBox Method 
 

Displays Rhino's check list box.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool[] ShowCheckListBox(
	string title,
	string message,
	IList items,
	IList<bool> checkState
)
```

**VB**<br />
``` VB
Public Shared Function ShowCheckListBox ( 
	title As String,
	message As String,
	items As IList,
	checkState As IList(Of Boolean)
) As Boolean()
```


#### Parameters
&nbsp;<dl><dt>title</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dialog title.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dialog message.</dd><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">System.Collections.IList</a><br />A list of items to show.</dd><dt>checkState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A list of true/false boolean values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>[]<br />An array or boolean values determining if the user checked the corresponding box. On error, null.

## See Also


#### Reference
<a href="T_Rhino_UI_Dialogs">Dialogs Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />