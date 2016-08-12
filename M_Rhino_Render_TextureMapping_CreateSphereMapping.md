# TextureMapping.CreateSphereMapping Method 
 

Create a spherical projection texture mapping.

**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static TextureMapping CreateSphereMapping(
	Sphere sphere
)
```

**VB**<br />
``` VB
Public Shared Function CreateSphereMapping ( 
	sphere As Sphere
) As TextureMapping
```


#### Parameters
&nbsp;<dl><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />sphere in world space used to define a spherical coordinate system. The longitude parameter maps (0,2pi) to texture "u" (0,1). The latitude paramter maps (-pi/2,+pi/2) to texture "v" (0,1). The radial parameter maps (0,r) to texture "w" (0,1).</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Render_TextureMapping">TextureMapping</a><br />TextureMapping instance if input is valid

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_TextureMapping">TextureMapping Class</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />