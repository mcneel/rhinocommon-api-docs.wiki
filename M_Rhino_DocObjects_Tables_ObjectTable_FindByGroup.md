# ObjectTable.FindByGroup Method 
 

Finds all RhinoObjects that are in a given group.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] FindByGroup(
	int groupIndex
)
```

**VB**<br />
``` VB
Public Function FindByGroup ( 
	groupIndex As Integer
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>groupIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of group to search for.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />An array of objects that belong to the specified group or null if no objects could be found.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />