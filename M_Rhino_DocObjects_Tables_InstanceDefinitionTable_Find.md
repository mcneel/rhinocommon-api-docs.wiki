# InstanceDefinitionTable.Find Method (Guid, Boolean)
 

Finds the instance definition with a given id.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public InstanceDefinition Find(
	Guid instanceId,
	bool ignoreDeletedInstanceDefinitions
)
```

**VB**<br />
``` VB
Public Function Find ( 
	instanceId As Guid,
	ignoreDeletedInstanceDefinitions As Boolean
) As InstanceDefinition
```


#### Parameters
&nbsp;<dl><dt>instanceId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Unique id of the instance definition to search for.</dd><dt>ignoreDeletedInstanceDefinitions</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true means don't search deleted instance definitions.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition</a><br />The specified instance definition, or null if nothing matching was found.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_InstanceDefinitionTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />