# RhinoObject.OnPicked Method 
 

Called when this object has been picked

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnPicked(
	PickContext context,
	IEnumerable<ObjRef> pickedItems
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnPicked ( 
	context As PickContext,
	pickedItems As IEnumerable(Of ObjRef)
)
```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_Rhino_Input_Custom_PickContext">Rhino.Input.Custom.PickContext</a><br />\[Missing <param name="context"/> documentation for "M:Rhino.DocObjects.RhinoObject.OnPicked(Rhino.Input.Custom.PickContext,System.Collections.Generic.IEnumerable{Rhino.DocObjects.ObjRef})"\]</dd><dt>pickedItems</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_DocObjects_ObjRef">ObjRef</a>)<br />Items that were picked. This parameter is enumerable because there may have been multiple sub-objects picked</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />