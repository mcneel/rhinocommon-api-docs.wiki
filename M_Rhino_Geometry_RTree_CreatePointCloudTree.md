# RTree.CreatePointCloudTree Method 
 

Constructs a new tree with an element for each pointcloud point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static RTree CreatePointCloudTree(
	PointCloud cloud
)
```

**VB**<br />
``` VB
Public Shared Function CreatePointCloudTree ( 
	cloud As PointCloud
) As RTree
```


#### Parameters
&nbsp;<dl><dt>cloud</dt><dd>Type: <a href="T_Rhino_Geometry_PointCloud">Rhino.Geometry.PointCloud</a><br />A pointcloud.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RTree">RTree</a><br />A new tree, or null on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />