# LinetypeTable.Find Method (String, Boolean)
 

Obsolete. Use the other overload.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Find(
	string name,
	bool ignoreDeletedLinetypes
)
```

**VB**<br />
``` VB
Public Function Find ( 
	name As String,
	ignoreDeletedLinetypes As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />search ignores case.</dd><dt>ignoreDeletedLinetypes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, deleted linetypes are not checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of the linetype with the given name -1 no linetype has the given name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LinetypeTable_Find">Find Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />