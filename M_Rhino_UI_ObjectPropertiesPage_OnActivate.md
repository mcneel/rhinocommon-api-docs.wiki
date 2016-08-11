# ObjectPropertiesPage.OnActivate Method 
 

Called when this page is activated/deactivated.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual bool OnActivate(
	bool active
)
```

**VB**<br />
``` VB
Public Overridable Function OnActivate ( 
	active As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>active</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true then this page is on top otherwise it is about to be hidden.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If true then the page is hidden and the requested page is not activated otherwise will not allow you to change the current page. Default returns true. The return value is currently ignored.

## See Also


#### Reference
<a href="T_Rhino_UI_ObjectPropertiesPage">ObjectPropertiesPage Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />