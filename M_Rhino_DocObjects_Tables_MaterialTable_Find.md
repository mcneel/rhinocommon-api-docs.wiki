# MaterialTable.Find Method (Guid, Boolean)
 

Finds a material with a matching id.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Find(
	Guid materialId,
	bool ignoreDeletedMaterials
)
```

**VB**<br />
``` VB
Public Function Find ( 
	materialId As Guid,
	ignoreDeletedMaterials As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>materialId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />A material ID to be found.</dd><dt>ignoreDeletedMaterials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, deleted materials are not checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of the material with the given name -1 no material has the given name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_MaterialTable">MaterialTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_MaterialTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />