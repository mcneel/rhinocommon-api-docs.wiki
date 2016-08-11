# Intersection.MeshMeshAccurate Method 
 

Intersects two meshes. Overlaps and near misses are handled.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Polyline[] MeshMeshAccurate(
	Mesh meshA,
	Mesh meshB,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function MeshMeshAccurate ( 
	meshA As Mesh,
	meshB As Mesh,
	tolerance As Double
) As Polyline()
```


#### Parameters
&nbsp;<dl><dt>meshA</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />First mesh for intersection.</dd><dt>meshB</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />Second mesh for intersection.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Intersection tolerance.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Polyline">Polyline</a>[]<br />An array of intersection polylines.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />