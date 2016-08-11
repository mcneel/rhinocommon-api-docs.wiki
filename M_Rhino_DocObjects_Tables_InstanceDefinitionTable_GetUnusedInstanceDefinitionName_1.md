# InstanceDefinitionTable.GetUnusedInstanceDefinitionName Method (String)
 

Gets unsed instance definition name used as default when creating new instance definitions.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public string GetUnusedInstanceDefinitionName(
	string root
)
```

**VB**<br />
``` VB
Public Function GetUnusedInstanceDefinitionName ( 
	root As String
) As String
```


#### Parameters
&nbsp;<dl><dt>root</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The returned name is 'root nn' If root is empty, then 'Block' (localized) is used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />An unused instance definition name string.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetUnusedInstanceDefinitionName">GetUnusedInstanceDefinitionName Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />