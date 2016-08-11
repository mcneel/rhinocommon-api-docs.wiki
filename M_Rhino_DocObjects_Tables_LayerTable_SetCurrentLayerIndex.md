# LayerTable.SetCurrentLayerIndex Method 
 

At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetCurrentLayerIndex(
	int layerIndex,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function SetCurrentLayerIndex ( 
	layerIndex As Integer,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>layerIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Value for new current layer. 0 <= layerIndex < LayerTable.Count. The layer's mode is automatically set to NormalMode.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, then no warning message box pops up if the current layer request can't be satisfied.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if current layer index successfully set.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />