# RevSurface.CreateFromSphere Method 
 

Constructs a new surface of revolution from the values of a sphere.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RevSurface CreateFromSphere(
	Sphere sphere
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromSphere ( 
	sphere As Sphere
) As RevSurface
```


#### Parameters
&nbsp;<dl><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />A sphere.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RevSurface">RevSurface</a><br />A new surface of revolution, or null if any of the inputs is invalid or on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RevSurface">RevSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />