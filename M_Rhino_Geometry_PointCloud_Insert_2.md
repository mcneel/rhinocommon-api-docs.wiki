# PointCloud.Insert Method (Int32, Point3d, Vector3d, Color)
 

Inserts a new point into the point list.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Insert(
	int index,
	Point3d point,
	Vector3d normal,
	Color color
)
```

**VB**<br />
``` VB
Public Sub Insert ( 
	index As Integer,
	point As Point3d,
	normal As Vector3d,
	color As Color
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Insertion index.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to append.</dd><dt>normal</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Normal vector of new point.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of new point.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PointCloud">PointCloud Class</a><br /><a href="Overload_Rhino_Geometry_PointCloud_Insert">Insert Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />