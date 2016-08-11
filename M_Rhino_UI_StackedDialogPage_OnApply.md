# StackedDialogPage.OnApply Method 
 

Called when stacked dialog OK button is pressed.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual bool OnApply()
```

**VB**<br />
``` VB
Public Overridable Function OnApply As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If return value is true then the dialog will be closed. A return of false means there was an error and dialog remains open so page can be properly updated.

## See Also


#### Reference
<a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />