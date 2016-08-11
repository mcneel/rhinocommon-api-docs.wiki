# File3dmObjectTable.AddLeader Method (String, Plane, IEnumerable(Point2d), ObjectAttributes)
 

Adds an annotation leader to the document.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddLeader(
	string text,
	Plane plane,
	IEnumerable<Point2d> points,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddLeader ( 
	text As String,
	plane As Plane,
	points As IEnumerable(Of Point2d),
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text.</dd><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane.</dd><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point2d">Point2d</a>)<br />A list, an array or any enumerable set of 2d points.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to brep.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object; or <a href="http://msdn2.microsoft.com/en-us/library/tek32c92" target="_blank">Empty</a> on failure.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddLeader">AddLeader Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />