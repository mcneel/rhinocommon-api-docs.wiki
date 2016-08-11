# File3dmObjectTable.AddPoints Method (IEnumerable(Point3f), ObjectAttributes)
 

Adds multiple points to the document.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid[] AddPoints(
	IEnumerable<Point3f> points,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddPoints ( 
	points As IEnumerable(Of Point3f),
	attributes As ObjectAttributes
) As Guid()
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3f">Point3f</a>)<br />Points to add.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to point objects.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[]<br />An array of object unique identifiers.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddPoints">AddPoints Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />