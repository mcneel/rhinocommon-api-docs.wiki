# BrepEdge.IsSmoothManifoldEdge Method 
 

For a manifold, non-boundary edge, decides whether or not the two surfaces on either side meet smoothly.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsSmoothManifoldEdge(
	double angleToleranceRadians = 0.0174532925199433
)
```

**VB**<br />
``` VB
Public Function IsSmoothManifoldEdge ( 
	Optional angleToleranceRadians As Double = 0.0174532925199433
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>angleToleranceRadians (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />used to decide if surface normals on either side are parallel.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if edge is manifold, has exactly 2 trims, and surface normals on either side agree to within angle_tolerance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepEdge">BrepEdge Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />