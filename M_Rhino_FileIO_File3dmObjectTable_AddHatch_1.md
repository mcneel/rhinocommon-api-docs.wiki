# File3dmObjectTable.AddHatch Method (Hatch, ObjectAttributes)
 

Adds a hatch to the document.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddHatch(
	Hatch hatch,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddHatch ( 
	hatch As Hatch,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>hatch</dt><dd>Type: <a href="T_Rhino_Geometry_Hatch">Rhino.Geometry.Hatch</a><br />A hatch.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to brep.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the hatch, or <a href="http://msdn2.microsoft.com/en-us/library/tek32c92" target="_blank">Empty</a> on failure.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddHatch">AddHatch Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />