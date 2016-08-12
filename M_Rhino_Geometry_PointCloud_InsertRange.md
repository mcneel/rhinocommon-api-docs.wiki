# PointCloud.InsertRange Method 
 

Append a collection of points to this point cloud.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void InsertRange(
	int index,
	IEnumerable<Point3d> points
)
```

**VB**<br />
``` VB
Public Sub InsertRange ( 
	index As Integer,
	points As IEnumerable(Of Point3d)
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index at which to insert the new collection.</dd><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to append.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PointCloud">PointCloud Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />