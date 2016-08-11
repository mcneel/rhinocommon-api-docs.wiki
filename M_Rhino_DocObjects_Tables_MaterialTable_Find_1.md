# MaterialTable.Find Method (String, Boolean)
 

Finds a meterial with a given name.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Find(
	string materialName,
	bool ignoreDeletedMaterials
)
```

**VB**<br />
``` VB
Public Function Find ( 
	materialName As String,
	ignoreDeletedMaterials As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>materialName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the material to search for. The search ignores case.</dd><dt>ignoreDeletedMaterials</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true means don't search deleted materials.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of the material with the given name -1 no material has the given name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_MaterialTable">MaterialTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_MaterialTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />