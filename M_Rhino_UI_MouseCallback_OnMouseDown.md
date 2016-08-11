# MouseCallback.OnMouseDown Method 
 

Called at the beginning of handling of a mouse down event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to true on the passed in event args Base class implementation of this function does nothing

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnMouseDown(
	MouseCallbackEventArgs e
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnMouseDown ( 
	e As MouseCallbackEventArgs
)
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_Rhino_UI_MouseCallbackEventArgs">Rhino.UI.MouseCallbackEventArgs</a><br />\[Missing <param name="e"/> documentation for "M:Rhino.UI.MouseCallback.OnMouseDown(Rhino.UI.MouseCallbackEventArgs)"\]</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_UI_MouseCallback">MouseCallback Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />