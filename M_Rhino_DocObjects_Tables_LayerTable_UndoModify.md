# LayerTable.UndoModify Method (Int32)
 

Restores the layer to its previous state, if the layer has been modified and the modification can be undone.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool UndoModify(
	int layerIndex
)
```

**VB**<br />
``` VB
Public Function UndoModify ( 
	layerIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>layerIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The layer index to be used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this layer had been modified and the modifications were undone.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LayerTable_UndoModify">UndoModify Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />