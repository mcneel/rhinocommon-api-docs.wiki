# Transform.PlanarProjection Method 
 

Constructs a projection transformation.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform PlanarProjection(
	Plane plane
)
```

**VB**<br />
``` VB
Public Shared Function PlanarProjection ( 
	plane As Plane
) As Transform
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane onto which everything will be perpendicularly projected.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which projects geometry onto a specified plane.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />