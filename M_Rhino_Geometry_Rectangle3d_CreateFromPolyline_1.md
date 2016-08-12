# Rectangle3d.CreateFromPolyline Method (IEnumerable(Point3d), Double, Double)
 

Attempts to create a Rectangle from a Polyline. In order for a polyline to qualify as a rectangle, it must have 4 or 5 corner points (i.e. it need not be closed). 
This overload also returns deviations.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Rectangle3d CreateFromPolyline(
	IEnumerable<Point3d> polyline,
	out double deviation,
	out double angleDeviation
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromPolyline ( 
	polyline As IEnumerable(Of Point3d),
	<OutAttribute> ByRef deviation As Double,
	<OutAttribute> ByRef angleDeviation As Double
) As Rectangle3d
```


#### Parameters
&nbsp;<dl><dt>polyline</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Polyline to parse.</dd><dt>deviation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />On success, the deviation will contain the largest deviation between the polyline and the rectangle.</dd><dt>angleDeviation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />On success, the angleDeviation will contain the largest deviation (in radians) between the polyline edges and the rectangle edges.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d</a><br />A rectangle that is shaped similarly to the polyline or Rectangle3d.Unset if the polyline does not represent a rectangle.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Rectangle3d">Rectangle3d Structure</a><br /><a href="Overload_Rhino_Geometry_Rectangle3d_CreateFromPolyline">CreateFromPolyline Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />