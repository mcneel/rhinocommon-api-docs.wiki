# RTree.CreatePointCloudTree Method 
 

Constructs a new tree with an element for each pointcloud point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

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

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RTree">RTree Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />