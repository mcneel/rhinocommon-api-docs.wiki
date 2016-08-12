# RevSurface.CreateFromTorus Method 
 

Constructs a new surface of revolution from the values of a torus.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RevSurface CreateFromTorus(
	Torus torus
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromTorus ( 
	torus As Torus
) As RevSurface
```


#### Parameters
&nbsp;<dl><dt>torus</dt><dd>Type: <a href="T_Rhino_Geometry_Torus">Rhino.Geometry.Torus</a><br />A torus.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RevSurface">RevSurface</a><br />A new surface of revolution, or null if any of the inputs is invalid or on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_RevSurface">RevSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />