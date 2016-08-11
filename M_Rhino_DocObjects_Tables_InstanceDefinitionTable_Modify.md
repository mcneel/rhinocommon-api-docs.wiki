# InstanceDefinitionTable.Modify Method (InstanceDefinition, String, String, Boolean)
 

Modifies the instance definition name and description. Does not change instance definition ID or geometry.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Modify(
	InstanceDefinition idef,
	string newName,
	string newDescription,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function Modify ( 
	idef As InstanceDefinition,
	newName As String,
	newDescription As String,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>idef</dt><dd>Type: <a href="T_Rhino_DocObjects_InstanceDefinition">Rhino.DocObjects.InstanceDefinition</a><br />The instance definition to be modified.</dd><dt>newName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new name.</dd><dt>newDescription</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new description string.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, information message boxes pop up when illegal changes are attempted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_InstanceDefinitionTable_Modify">Modify Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />