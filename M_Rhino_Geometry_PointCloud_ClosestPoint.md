# PointCloud.ClosestPoint Method 
 

Returns index of the closest point in the point cloud to a given test point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int ClosestPoint(
	Point3d testPoint
)
```

**VB**<br />
``` VB
Public Function ClosestPoint ( 
	testPoint As Point3d
) As Integer
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of point in the point cloud on success. -1 on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PointCloud">PointCloud Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />