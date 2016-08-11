# ObjectTable.Duplicate Method (RhinoObject)
 

Duplicates the object that is referenced by obj. 
Same as TransformObject(obj, <a href="P_Rhino_Geometry_Transform_Identity">Transform.Identity</a>y, false)


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid Duplicate(
	RhinoObject obj
)
```

**VB**<br />
``` VB
Public Function Duplicate ( 
	obj As RhinoObject
) As Guid
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />A Rhino object to duplicate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The new object ID.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Duplicate">Duplicate Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />