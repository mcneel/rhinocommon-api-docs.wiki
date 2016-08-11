# ObjectTable.Purge Method (RhinoObject)
 

Removes object from document and deletes the pointer. Typically you will want to call Delete instead in order to keep the object on the undo list.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Purge(
	RhinoObject rhinoObject
)
```

**VB**<br />
``` VB
Public Function Purge ( 
	rhinoObject As RhinoObject
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>rhinoObject</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />A Rhino object that will be deleted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object was purged; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Purge">Purge Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />