# ObjectTable.AddArc Method (Arc, ObjectAttributes)
 

Adds a curve object to the document representing an arc.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddArc(
	Arc arc,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddArc ( 
	arc As Arc,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>arc</dt><dd>Type: <a href="T_Rhino_Geometry_Arc">Rhino.Geometry.Arc</a><br />An arc value.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to arc.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddArc">AddArc Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />