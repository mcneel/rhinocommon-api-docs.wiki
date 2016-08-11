# ObjectTable.Delete Method (RhinoObject, Boolean, Boolean)
 

Deletes object from document. The deletion can be undone by calling UndeleteObject().

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Delete(
	RhinoObject obj,
	bool quiet,
	bool ignoreModes
)
```

**VB**<br />
``` VB
Public Function Delete ( 
	obj As RhinoObject,
	quiet As Boolean,
	ignoreModes As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />The object to delete.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, a message box will appear when an object cannot be deleted.</dd><dt>ignoreModes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, locked and hidden objects are deleted. If false objects that are locked, hidden, or on locked or hidden layers are not deleted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Delete">Delete Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />