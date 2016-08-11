# GroupTable.AddToGroup Method (Int32, IEnumerable(Guid))
 

Adds a list of objects to an existing group.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool AddToGroup(
	int groupIndex,
	IEnumerable<Guid> objectIds
)
```

**VB**<br />
``` VB
Public Function AddToGroup ( 
	groupIndex As Integer,
	objectIds As IEnumerable(Of Guid)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>groupIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The group index value.</dd><dt>objectIds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>)<br />An array, a list or any enumerable set of IDs to objects.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if at least an operation was successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_GroupTable">GroupTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_GroupTable_AddToGroup">AddToGroup Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />