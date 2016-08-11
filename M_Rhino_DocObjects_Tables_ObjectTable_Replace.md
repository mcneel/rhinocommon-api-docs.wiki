# ObjectTable.Replace Method (ObjRef, RhinoObject)
 

Replaces one object with another. Conceptually, this function is the same as calling Setting new_object attributes = old_object attributes DeleteObject(old_object); AddObject(old_object);

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Replace(
	ObjRef objref,
	RhinoObject newObject
)
```

**VB**<br />
``` VB
Public Function Replace ( 
	objref As ObjRef,
	newObject As RhinoObject
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>objref</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjRef">Rhino.DocObjects.ObjRef</a><br />reference to old object to be replaced. The objref.Object() will be deleted.</dd><dt>newObject</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />new replacement object - must not be in document.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Replace">Replace Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />