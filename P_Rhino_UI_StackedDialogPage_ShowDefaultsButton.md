# StackedDialogPage.ShowDefaultsButton Property 
 

Called when this page is activated.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual bool ShowDefaultsButton { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property ShowDefaultsButton As Boolean
	Get
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true : if the page wants the "Defaults" button to appear. false : if the page does not want the "Defaults" button to appear. Default returns false Note: returning false implies that OnDefaults() method will never get called.

## See Also


#### Reference
<a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />