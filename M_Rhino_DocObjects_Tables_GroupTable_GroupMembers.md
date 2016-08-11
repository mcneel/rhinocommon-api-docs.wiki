# GroupTable.GroupMembers Method 
 

Gets an array of all of the objects in a group.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] GroupMembers(
	int groupIndex
)
```

**VB**<br />
``` VB
Public Function GroupMembers ( 
	groupIndex As Integer
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>groupIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the group in this table.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array with all the objects in the specified group.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_GroupTable">GroupTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />