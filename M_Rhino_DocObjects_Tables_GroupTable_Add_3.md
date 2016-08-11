# GroupTable.Add Method (String, IEnumerable(Guid))
 

Adds a new group to the group table with a set of objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	string groupName,
	IEnumerable<Guid> objectIds
)
```

**VB**<br />
``` VB
Public Function Add ( 
	groupName As String,
	objectIds As IEnumerable(Of Guid)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>groupName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of new group.</dd><dt>objectIds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>)<br />An array, a list or any enumerable set of object IDs.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of new group. 
-1 group not added because a group with that name already exists.


## Remarks
In some cases, calling Add() can cause the group indices to become invalid.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_GroupTable">GroupTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_GroupTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />