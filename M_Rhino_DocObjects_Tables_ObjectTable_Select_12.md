# ObjectTable.Select Method (Guid, Boolean, Boolean, Boolean)
 

Select or deselects a single object.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Select(
	Guid objectId,
	bool select,
	bool syncHighlight,
	bool persistentSelect
)
```

**VB**<br />
``` VB
Public Function Select ( 
	objectId As Guid,
	select As Boolean,
	syncHighlight As Boolean,
	persistentSelect As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>objectId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Id of object to select.</dd><dt>select</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the object will be selected, if false, it will be deselected.</dd><dt>syncHighlight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then the object is highlighted if it is selected and unhighlighted if is is not selected.</dd><dt>persistentSelect</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Objects that are persistently selected stay selected when a command terminates.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Select">Select Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />