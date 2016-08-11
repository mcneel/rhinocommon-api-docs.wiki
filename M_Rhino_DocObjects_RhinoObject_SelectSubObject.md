# RhinoObject.SelectSubObject Method 
 

Reports if an object can be selected.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int SelectSubObject(
	ComponentIndex componentIndex,
	bool select,
	bool syncHighlight
)
```

**VB**<br />
``` VB
Public Function SelectSubObject ( 
	componentIndex As ComponentIndex,
	select As Boolean,
	syncHighlight As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>componentIndex</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentIndex">Rhino.Geometry.ComponentIndex</a><br />Index of subobject to check.</dd><dt>select</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The new selection state; true activates selection.</dd><dt>syncHighlight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />(default=true) If true, then the object is highlighted if it is selected and unhighlighted if is is not selected.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />0: object is not selected 1: object is selected 2: object is selected persistently.

## Remarks
Objects that are locked, hidden, or on locked or hidden layers cannot be selected. If IsSelectableWithGripsOn() returns false, then an that object is not selectable if it has grips turned on.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />