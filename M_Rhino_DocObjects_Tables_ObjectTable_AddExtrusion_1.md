# ObjectTable.AddExtrusion Method (Extrusion, ObjectAttributes)
 

Adds an extrusion object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddExtrusion(
	Extrusion extrusion,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddExtrusion ( 
	extrusion As Extrusion,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>extrusion</dt><dd>Type: <a href="T_Rhino_Geometry_Extrusion">Rhino.Geometry.Extrusion</a><br />A duplicate of this extrusion is added to Rhino.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes that will be linked with the extrusion object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddExtrusion">AddExtrusion Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />