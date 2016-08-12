# Mesh.ClosestPoint Method (Point3d, Point3d, Vector3d, Double)
 

Gets the point on the mesh that is closest to a given test point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int ClosestPoint(
	Point3d testPoint,
	out Point3d pointOnMesh,
	out Vector3d normalAtPoint,
	double maximumDistance
)
```

**VB**<br />
``` VB
Public Function ClosestPoint ( 
	testPoint As Point3d,
	<OutAttribute> ByRef pointOnMesh As Point3d,
	<OutAttribute> ByRef normalAtPoint As Vector3d,
	maximumDistance As Double
) As Integer
```


#### Parameters
&nbsp;<dl><dt>testPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to seach for.</dd><dt>pointOnMesh</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point on the mesh closest to testPoint.</dd><dt>normalAtPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The normal vector of the mesh at the closest point.</dd><dt>maximumDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Optional upper bound on the distance from test point to the mesh. If you are only interested in finding a point Q on the mesh when testPoint.DistanceTo(Q) < maximumDistance, then set maximumDistance to that value. This parameter is ignored if you pass 0.0 for a maximumDistance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of face that the closest point lies on if successful. -1 if not successful; the value of pointOnMesh is undefined.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_ClosestPoint">ClosestPoint Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />