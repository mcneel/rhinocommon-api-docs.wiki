# Dialogs.ShowComboListBox Method 
 

Displays Rhino's combo list box.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Object ShowComboListBox(
	string title,
	string message,
	IList items
)
```

**VB**<br />
``` VB
Public Shared Function ShowComboListBox ( 
	title As String,
	message As String,
	items As IList
) As Object
```


#### Parameters
&nbsp;<dl><dt>title</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dialog title.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dialog message.</dd><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">System.Collections.IList</a><br />A list of items to show.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />
selected item.

null if the user canceled.


## See Also


#### Reference
<a href="T_Rhino_UI_Dialogs">Dialogs Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />