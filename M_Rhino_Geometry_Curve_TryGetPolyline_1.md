# Curve.TryGetPolyline Method (Polyline, Double[])
 

Several types of Curve can have the form of a polyline including a degree 1 NurbsCurve, a PolylineCurve, and a PolyCurve all of whose segments are some form of polyline. IsPolyline tests a curve to see if it can be represented as a polyline.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetPolyline(
	out Polyline polyline,
	out double[] parameters
)
```

**VB**<br />
``` VB
Public Function TryGetPolyline ( 
	<OutAttribute> ByRef polyline As Polyline,
	<OutAttribute> ByRef parameters As Double()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>polyline</dt><dd>Type: <a href="T_Rhino_Geometry_Polyline">Rhino.Geometry.Polyline</a><br />If true is returned, then the polyline form is returned here.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />if true is returned, then the parameters of the polyline points are returned here.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this curve can be represented as a polyline; otherwise, false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_TryGetPolyline">TryGetPolyline Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />