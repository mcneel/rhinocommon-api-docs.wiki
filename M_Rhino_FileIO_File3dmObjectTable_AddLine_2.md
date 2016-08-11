# File3dmObjectTable.AddLine Method (Point3d, Point3d)
 

Adds a line object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddLine(
	Point3d from,
	Point3d to
)
```

**VB**<br />
``` VB
Public Function AddLine ( 
	from As Point3d,
	to As Point3d
) As Guid
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A line start point.</dd><dt>to</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A line end point.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier of new rhino object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddLine">AddLine Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />