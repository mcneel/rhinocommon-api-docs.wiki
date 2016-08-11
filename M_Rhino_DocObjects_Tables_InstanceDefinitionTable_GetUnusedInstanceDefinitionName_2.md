# InstanceDefinitionTable.GetUnusedInstanceDefinitionName Method (String, UInt32)
 

Gets unsed instance definition name used as default when creating new instance definitions.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public string GetUnusedInstanceDefinitionName(
	string root,
	uint defaultSuffix
)
```

**VB**<br />
``` VB
Public Function GetUnusedInstanceDefinitionName ( 
	root As String,
	defaultSuffix As UInteger
) As String
```


#### Parameters
&nbsp;<dl><dt>root</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The returned name is 'root nn' If root is empty, then 'Block' (localized) is used.</dd><dt>defaultSuffix</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Unique names are created by appending a decimal number to the localized term for "Block" as in "Block 01", "Block 02", and so on. When defaultSuffix is supplied, the search for an unused name begins at "Block suffix".</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />An unused instance definition name string.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetUnusedInstanceDefinitionName">GetUnusedInstanceDefinitionName Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />