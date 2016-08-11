# ObjectTable.Select Method (IEnumerable(ObjRef), Boolean)
 

Selects or deselects a collection of objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Select(
	IEnumerable<ObjRef> objRefs,
	bool select
)
```

**VB**<br />
``` VB
Public Function Select ( 
	objRefs As IEnumerable(Of ObjRef),
	select As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>objRefs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_DocObjects_ObjRef">ObjRef</a>)<br />References to objects to select or deselect.</dd><dt>select</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, objects will be selected. If false, objects will be deselected.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of objects successfully selected or deselected.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Select">Select Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />