# GroupTable.Find Method 
 

Finds a group with a given name.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Find(
	string groupName,
	bool ignoreDeletedGroups
)
```

**VB**<br />
``` VB
Public Function Find ( 
	groupName As String,
	ignoreDeletedGroups As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>groupName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of group to search for. Ignores case.</dd><dt>ignoreDeletedGroups</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />This parameter is ignored. Deleted groups are never searched.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of the group with the given name. -1 no group found with the given name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_GroupTable">GroupTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />