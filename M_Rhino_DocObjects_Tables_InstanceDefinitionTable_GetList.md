# InstanceDefinitionTable.GetList Method 
 

Gets an array of instance definitions.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public InstanceDefinition[] GetList(
	bool ignoreDeleted
)
```

**VB**<br />
``` VB
Public Function GetList ( 
	ignoreDeleted As Boolean
) As InstanceDefinition()
```


#### Parameters
&nbsp;<dl><dt>ignoreDeleted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true then deleted idefs are filtered out.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition</a>[]<br />An array of instance definitions. This can be empty, but not null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />