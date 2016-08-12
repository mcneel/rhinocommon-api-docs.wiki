# PointCloud.AddRange Method (IEnumerable(Point3d), IEnumerable(Vector3d), IEnumerable(Color))
 

Appends a collection of points and normal vectors to this point cloud.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void AddRange(
	IEnumerable<Point3d> points,
	IEnumerable<Vector3d> normals,
	IEnumerable<Color> colors
)
```

**VB**<br />
``` VB
Public Sub AddRange ( 
	points As IEnumerable(Of Point3d),
	normals As IEnumerable(Of Vector3d),
	colors As IEnumerable(Of Color)
)
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to append.</dd><dt>normals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Vector3d">Vector3d</a>)<br />Normal Vectors to append.</dd><dt>colors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a>)<br />Colors to append.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PointCloud">PointCloud Class</a><br /><a href="Overload_Rhino_Geometry_PointCloud_AddRange">AddRange Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />