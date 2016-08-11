# File3dmObjectTable.AddLinearDimension Method (LinearDimension, ObjectAttributes)
 

Adds a linear dimension to the 3dm file object table.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddLinearDimension(
	LinearDimension dimension,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddLinearDimension ( 
	dimension As LinearDimension,
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>dimension</dt><dd>Type: <a href="T_Rhino_Geometry_LinearDimension">Rhino.Geometry.LinearDimension</a><br />A dimension.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to dimension.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddLinearDimension">AddLinearDimension Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />