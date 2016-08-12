# IntersectionEvent.SurfaceOverlapParameter Method 
 

If this instance records a Curve|Surface intersection event, <i>and</i> the intersection type if <b>overlap</b>, then use this function to get the U and V domains on the surface where the overlap occurs.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SurfaceOverlapParameter(
	out Interval uDomain,
	out Interval vDomain
)
```

**VB**<br />
``` VB
Public Sub SurfaceOverlapParameter ( 
	<OutAttribute> ByRef uDomain As Interval,
	<OutAttribute> ByRef vDomain As Interval
)
```


#### Parameters
&nbsp;<dl><dt>uDomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Domain along surface U direction for overlap event.</dd><dt>vDomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Domain along surface V direction for overlap event.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_IntersectionEvent">IntersectionEvent Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />