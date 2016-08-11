# RhinoObject.IsSelectable Method 
 

Reports if an object can be selected.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsSelectable()
```

**VB**<br />
``` VB
Public Function IsSelectable As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if object is capable of being selected.

## Remarks
Objects that are locked, hidden, or on locked or hidden layers cannot be selected. If IsSelectableWithGripsOn() returns false, then an that object is not selectable if it has grips turned on.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="Overload_Rhino_DocObjects_RhinoObject_IsSelectable">IsSelectable Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />