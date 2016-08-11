# ObjectTable.UnselectAll Method (Boolean)
 

Unselect objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int UnselectAll(
	bool ignorePersistentSelections
)
```

**VB**<br />
``` VB
Public Function UnselectAll ( 
	ignorePersistentSelections As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>ignorePersistentSelections</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, then objects that are persistently selected will not be unselected.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of object that were unselected.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_UnselectAll">UnselectAll Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />