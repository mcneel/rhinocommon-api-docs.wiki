# LayerTable.Delete Method 
 

Deletes layer.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Delete(
	int layerIndex,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function Delete ( 
	layerIndex As Integer,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>layerIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />zero based index of layer to delete. This must be in the range 0 <= layerIndex < LayerTable.Count.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, no warning message box appears if a layer the layer cannot be deleted because it is the current layer or it contains active geometry.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. false if layerIndex is out of range or the the layer cannot be deleted because it is the current layer or because it layer contains active geometry.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />