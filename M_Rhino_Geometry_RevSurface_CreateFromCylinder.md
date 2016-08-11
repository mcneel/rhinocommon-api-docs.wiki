# RevSurface.CreateFromCylinder Method 
 

Constructs a new surface of revolution from the values of a cylinder.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static RevSurface CreateFromCylinder(
	Cylinder cylinder
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCylinder ( 
	cylinder As Cylinder
) As RevSurface
```


#### Parameters
&nbsp;<dl><dt>cylinder</dt><dd>Type: <a href="T_Rhino_Geometry_Cylinder">Rhino.Geometry.Cylinder</a><br />A cylinder.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_RevSurface">RevSurface</a><br />A new surface of revolution, or null if any of the inputs is invalid or on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_RevSurface">RevSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />