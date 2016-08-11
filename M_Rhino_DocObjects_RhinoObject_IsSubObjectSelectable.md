# RhinoObject.IsSubObjectSelectable Method 
 

Reports if a subobject can be selected.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsSubObjectSelectable(
	ComponentIndex componentIndex,
	bool ignoreSelectionState
)
```

**VB**<br />
``` VB
Public Function IsSubObjectSelectable ( 
	componentIndex As ComponentIndex,
	ignoreSelectionState As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>componentIndex</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentIndex">Rhino.Geometry.ComponentIndex</a><br />index of subobject to check.</dd><dt>ignoreSelectionState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then selected objects are selectable. If false, then selected objects are not selectable.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified subobject can be selected.

## Remarks
Objects that are locked, hidden, or on locked or hidden layers cannot be selected. If IsSelectableWithGripsOn() returns false, then that object is not selectable if it has grips turned on.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />