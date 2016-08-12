# TextureMapping.CreatePlaneMapping Method 
 

Create a planar projection texture mapping

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static TextureMapping CreatePlaneMapping(
	Plane plane,
	Interval dx,
	Interval dy,
	Interval dz
)
```

**VB**<br />
``` VB
Public Shared Function CreatePlaneMapping ( 
	plane As Plane,
	dx As Interval,
	dy As Interval,
	dz As Interval
) As TextureMapping
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane to use for mapping.</dd><dt>dx</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />portion of the plane's x axis that is mapped to [0,1] (can be a decreasing interval)</dd><dt>dy</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />portion of the plane's y axis that is mapped to [0,1] (can be a decreasing interval)</dd><dt>dz</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />portion of the plane's z axis that is mapped to [0,1] (can be a decreasing interval)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Render_TextureMapping">TextureMapping</a><br />TextureMapping instance if input is valid

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_TextureMapping">TextureMapping Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />