# ObjectTable.AddEllipse Method (Ellipse, ObjectAttributes)
 

Adds a curve object to the document representing an ellipse.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddEllipse(
	Ellipse ellipse,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddEllipse ( 
	ellipse As Ellipse,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>ellipse</dt><dd>Type: <a href="T_Rhino_Geometry_Ellipse">Rhino.Geometry.Ellipse</a><br />An ellipse value.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to ellipse.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_AddEllipse">AddEllipse Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />