# CustomObjectGrips.NeighborGrip Method 
 

Get neighbors.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual GripObject NeighborGrip(
	int gripIndex,
	int dr,
	int ds,
	int dt,
	bool wrap
)
```

**VB**<br />
``` VB
Protected Overridable Function NeighborGrip ( 
	gripIndex As Integer,
	dr As Integer,
	ds As Integer,
	dt As Integer,
	wrap As Boolean
) As GripObject
```


#### Parameters
&nbsp;<dl><dt>gripIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of grip where the search begins.</dd><dt>dr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
1 = next grip in the first parameter direction.

-1 = prev grip in the first parameter direction.</dd><dt>ds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
1 = next grip in the second parameter direction.

-1 = prev grip in the second parameter direction.</dd><dt>dt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
1 = next grip in the third parameter direction.

-1 = prev grip in the third parameter direction.</dd><dt>wrap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true and object is "closed", the search will wrap.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_GripObject">GripObject</a><br />Pointer to the desired neighbor or NULL if there is no neighbor.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomObjectGrips">CustomObjectGrips Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />