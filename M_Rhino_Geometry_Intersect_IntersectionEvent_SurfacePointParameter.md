# IntersectionEvent.SurfacePointParameter Method 
 

If this instance records a Curve|Surface intersection event, <i>and</i> the intersection type is <b>point</b>, then use this function to get the U and V parameters on the surface where the intersection occurs.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SurfacePointParameter(
	out double u,
	out double v
)
```

**VB**<br />
``` VB
Public Sub SurfacePointParameter ( 
	<OutAttribute> ByRef u As Double,
	<OutAttribute> ByRef v As Double
)
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on surface u direction where the intersection occurs.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on surface v direction where the intersection occurs.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_IntersectionEvent">IntersectionEvent Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />