# TextureMapping.CreateBoxMapping Method 
 

Create a box projection texture mapping.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static TextureMapping CreateBoxMapping(
	Plane plane,
	Interval dx,
	Interval dy,
	Interval dz,
	bool capped
)
```

**VB**<br />
``` VB
Public Shared Function CreateBoxMapping ( 
	plane As Plane,
	dx As Interval,
	dy As Interval,
	dz As Interval,
	capped As Boolean
) As TextureMapping
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The sides of the box the box are parallel to the plane's coordinate planes. The dx, dy, dz intervals determine the location of the sides.</dd><dt>dx</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Determines the location of the front and back planes. The vector plane.xaxis is perpendicular to these planes and they pass through plane.PointAt(dx[0],0,0) and plane.PointAt(dx[1],0,0), respectivly.</dd><dt>dy</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Determines the location of the left and right planes. The vector plane.yaxis is perpendicular to these planes and they pass through plane.PointAt(0,dy[0],0) and plane.PointAt(0,dy[1],0), respectivly.</dd><dt>dz</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Determines the location of the top and bottom planes. The vector plane.zaxis is perpendicular to these planes and they pass through plane.PointAt(0,0,dz[0]) and plane.PointAt(0,0,dz[1]), respectivly.</dd><dt>capped</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the box is treated as a finite capped box.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Render_TextureMapping">TextureMapping</a><br />TextureMapping instance if input is valid

## Remarks
When m_texture_space = divided, the box is mapped to texture space as follows: If the box is not capped, then each side maps to 1/4 of the texture map. v=1+---------+---------+---------+---------+ | x=dx[1] | y=dy[1] | x=dx[0] | y=dy[0] | | Front | Right | Back | Left | | --y-> | <-x-- | <-y-- | --x-> | v=0+---------+---------+---------+---------+ 0/4 <=u<= 1/4 <=u<= 2/4 <=u<= 3/4 <=u<= 4/4 If the box is capped, then each side and cap gets 1/6 of the texture map. v=1+---------+---------+---------+---------+---------+---------+ | x=dx[1] | y=dy[1] | x=dx[0] | y=dy[0] | z=dx[1] | z=dz[0] | | Front | Right | Back | Left | Top | Bottom | | --y-> | <x-- | <-y-- | --x-> | --x-> | --x-> | v=0+---------+---------+---------+---------+---------+---------+ 0/6 <=u<= 1/6 <=u<= 2/6 <=u<= 3/6 <=u<= 4/6 <=u<= 5/6 <=u<= 6/6

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_TextureMapping">TextureMapping Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />