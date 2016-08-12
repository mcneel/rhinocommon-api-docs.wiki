# Curve.ClosestPoints Method (IEnumerable(GeometryBase), Point3d, Point3d, Int32, Double)
 

Finds the object (and the closest point in that object) that is closest to this curve. 
<a href="T_Rhino_Geometry_Brep">Breps</a>, <a href="T_Rhino_Geometry_Surface">surfaces</a>, <a href="T_Rhino_Geometry_Curve">curves</a> and <a href="T_Rhino_Geometry_PointCloud">point clouds</a> are examples of objects that can be passed to this function.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ClosestPoints(
	IEnumerable<GeometryBase> geometry,
	out Point3d pointOnCurve,
	out Point3d pointOnObject,
	out int whichGeometry,
	double maximumDistance
)
```

**VB**<br />
``` VB
Public Function ClosestPoints ( 
	geometry As IEnumerable(Of GeometryBase),
	<OutAttribute> ByRef pointOnCurve As Point3d,
	<OutAttribute> ByRef pointOnObject As Point3d,
	<OutAttribute> ByRef whichGeometry As Integer,
	maximumDistance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />A list, an array or any enumerable set of geometry to search.</dd><dt>pointOnCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point on curve. This out parameter is assigned during this call.</dd><dt>pointOnObject</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The point on geometry. This out parameter is assigned during this call.</dd><dt>whichGeometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the geometry. This out parameter is assigned during this call.</dd><dt>maximumDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Maximum allowable distance. Past this distance, the research is given up and false is returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success; false if no object was found or selected.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If geometry is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ClosestPoints">ClosestPoints Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />