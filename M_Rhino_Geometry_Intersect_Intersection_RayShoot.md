# Intersection.RayShoot Method 
 

Computes point intersections that occur when shooting a ray to a collection of surfaces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Point3d[] RayShoot(
	Ray3d ray,
	IEnumerable<GeometryBase> geometry,
	int maxReflections
)
```

**VB**<br />
``` VB
Public Shared Function RayShoot ( 
	ray As Ray3d,
	geometry As IEnumerable(Of GeometryBase),
	maxReflections As Integer
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>ray</dt><dd>Type: <a href="T_Rhino_Geometry_Ray3d">Rhino.Geometry.Ray3d</a><br />A ray used in intersection.</dd><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />Only Surface and Brep objects are currently supported. Trims are ignored on Breps.</dd><dt>maxReflections</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of reflections. This value should be any value between 1 and 1000, inclusive.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />An array of points: one for each face that was passed by the faceIds out reference.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>geometry is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>maxReflections is strictly outside the [1-1000] range.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_Intersection">Intersection Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />