# LayerTable.Undelete Method 
 

Undeletes a layer that has been deleted by DeleteLayer().

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Undelete(
	int layerIndex
)
```

**VB**<br />
``` VB
Public Function Undelete ( 
	layerIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>layerIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />zero based index of layer to undelete. This must be in the range 0 <= layerIndex < LayerTable.Count.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />