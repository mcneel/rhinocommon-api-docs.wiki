# LayerTable.Modify Method 
 

Modifies layer settings.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Modify(
	Layer newSettings,
	int layerIndex,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function Modify ( 
	newSettings As Layer,
	layerIndex As Integer,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>newSettings</dt><dd>Type: <a href="T_Rhino_DocObjects_Layer">Rhino.DocObjects.Layer</a><br />This information is copied.</dd><dt>layerIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />zero based index of layer to set. This must be in the range 0 <= layerIndex < LayerTable.Count.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, information message boxes pop up when illegal changes are attempted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. false if layerIndex is out of range or the settings attempt to lock or hide the current layer.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />