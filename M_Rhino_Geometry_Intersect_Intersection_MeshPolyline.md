# Intersection.MeshPolyline Method 
 

Finds the intersection of a mesh and a polyline.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3d[] MeshPolyline(
	Mesh mesh,
	PolylineCurve curve,
	out int[] faceIds
)
```

**VB**<br />
``` VB
Public Shared Function MeshPolyline ( 
	mesh As Mesh,
	curve As PolylineCurve,
	<OutAttribute> ByRef faceIds As Integer()
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />A mesh to intersect.</dd><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_PolylineCurve">Rhino.Geometry.PolylineCurve</a><br />A polyline curves to intersect.</dd><dt>faceIds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />The indices of the intersecting faces. This out reference is assigned during the call.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />An array of points: one for each face that was passed by the faceIds out reference.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />