# File3dmObjectTable.AddSphere Method (Sphere, ObjectAttributes)
 

Adds a surface object to the document representing a sphere.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddSphere(
	Sphere sphere,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddSphere ( 
	sphere As Sphere,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />A sphere to add.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to link with the sphere.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddSphere">AddSphere Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />