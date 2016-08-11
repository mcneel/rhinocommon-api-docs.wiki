# File3dmObjectTable.AddPointCloud Method (IEnumerable(Point3d))
 

Adds a point cloud object to the document.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddPointCloud(
	IEnumerable<Point3d> points
)
```

**VB**<br />
``` VB
Public Function AddPointCloud ( 
	points As IEnumerable(Of Point3d)
) As Guid
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />A list, an array or any enumerable set of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddPointCloud">AddPointCloud Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />