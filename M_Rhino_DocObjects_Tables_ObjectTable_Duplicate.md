# ObjectTable.Duplicate Method (ObjRef)
 

Duplicates the object that is referenced by objref. 
Same as Transform(objref, <a href="P_Rhino_Geometry_Transform_Identity">Transform.Identity</a>, false)


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid Duplicate(
	ObjRef objref
)
```

**VB**<br />
``` VB
Public Function Duplicate ( 
	objref As ObjRef
) As Guid
```


#### Parameters
&nbsp;<dl><dt>objref</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjRef">Rhino.DocObjects.ObjRef</a><br />A Rhino object reference to follow for object duplication.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The new object ID.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Duplicate">Duplicate Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />