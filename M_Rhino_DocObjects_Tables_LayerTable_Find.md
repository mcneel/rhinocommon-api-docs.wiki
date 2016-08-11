# LayerTable.Find Method (Guid, Boolean)
 

Finds a layer with a matching ID.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Find(
	Guid layerId,
	bool ignoreDeletedLayers
)
```

**VB**<br />
``` VB
Public Function Find ( 
	layerId As Guid,
	ignoreDeletedLayers As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>layerId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />A valid layer ID.</dd><dt>ignoreDeletedLayers</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, deleted layers are not checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of the layer with the given name -1 no layer has the given name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LayerTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />