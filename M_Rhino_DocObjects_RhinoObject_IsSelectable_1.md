# RhinoObject.IsSelectable Method (Boolean, Boolean, Boolean, Boolean)
 

Reports if an object can be selected.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsSelectable(
	bool ignoreSelectionState,
	bool ignoreGripsState,
	bool ignoreLayerLocking,
	bool ignoreLayerVisibility
)
```

**VB**<br />
``` VB
Public Function IsSelectable ( 
	ignoreSelectionState As Boolean,
	ignoreGripsState As Boolean,
	ignoreLayerLocking As Boolean,
	ignoreLayerVisibility As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>ignoreSelectionState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then selected objects are selectable. If false, then selected objects are not selectable.</dd><dt>ignoreGripsState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then objects with grips on can be selected. If false, then the value returned by the object's IsSelectableWithGripsOn() function decides if the object can be selected.</dd><dt>ignoreLayerLocking</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then objects on locked layers are selectable. If false, then objects on locked layers are not selectable.</dd><dt>ignoreLayerVisibility</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then objects on hidden layers are selectable. If false, then objects on hidden layers are not selectable.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if object is capable of being selected.

## Remarks
Objects that are locked, hidden, or on locked or hidden layers cannot be selected. If IsSelectableWithGripsOn() returns false, then an that object is not selectable if it has grips turned on.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="Overload_Rhino_DocObjects_RhinoObject_IsSelectable">IsSelectable Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />