# ObjectTable.Replace Method (ObjRef, TextEntity)
 

Replaces one object with new text object.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Replace(
	ObjRef objref,
	TextEntity text
)
```

**VB**<br />
``` VB
Public Function Replace ( 
	objref As ObjRef,
	text As TextEntity
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>objref</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjRef">Rhino.DocObjects.ObjRef</a><br />reference to old object to be replaced. The objref.Object() will be deleted.</dd><dt>text</dt><dd>Type: <a href="T_Rhino_Geometry_TextEntity">Rhino.Geometry.TextEntity</a><br />new text to be added A duplicate of the text is added to the Rhino model.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Replace">Replace Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />