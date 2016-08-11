# RhinoObject.OnPick Method 
 

Called to determine if this object or some sub-portion of this object should be picked given a pick context.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual IEnumerable<ObjRef> OnPick(
	PickContext context
)
```

**VB**<br />
``` VB
Protected Overridable Function OnPick ( 
	context As PickContext
) As IEnumerable(Of ObjRef)
```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="T_Rhino_Input_Custom_PickContext">Rhino.Input.Custom.PickContext</a><br />\[Missing <param name="context"/> documentation for "M:Rhino.DocObjects.RhinoObject.OnPick(Rhino.Input.Custom.PickContext)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Rhino_DocObjects_ObjRef">ObjRef</a>)<br />\[Missing <returns> documentation for "M:Rhino.DocObjects.RhinoObject.OnPick(Rhino.Input.Custom.PickContext)"\]

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />