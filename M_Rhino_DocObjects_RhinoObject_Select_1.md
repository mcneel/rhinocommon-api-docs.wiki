# RhinoObject.Select Method (Boolean, Boolean)
 

Selects an object.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Select(
	bool on,
	bool syncHighlight
)
```

**VB**<br />
``` VB
Public Function Select ( 
	on As Boolean,
	syncHighlight As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>on</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The new selection state; true activates selection.</dd><dt>syncHighlight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the object is hightlighted if it is selected and not hightlighted if is is not selected. 
Highlighting can be and stay out of sync, as its specification is independent.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
0: object is not selected.

1: object is selected.

2: object is selected persistently.


## Remarks
Objects that are locked, hidden, or on locked or hidden layers cannot be selected. If IsSelectableWithGripsOn() returns false, then an that object is not selectable if it has grips turned on.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="Overload_Rhino_DocObjects_RhinoObject_Select">Select Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />