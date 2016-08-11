# GroupTable.Add Method (String)
 

Adds a new empty group to the group table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	string groupName
)
```

**VB**<br />
``` VB
Public Function Add ( 
	groupName As String
) As Integer
```


#### Parameters
&nbsp;<dl><dt>groupName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />name of new group.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of new group. -1 group not added because a group with that name already exists.

## Remarks
In some cases, calling Add() can cause the group indices to become invalid.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_GroupTable">GroupTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_GroupTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />