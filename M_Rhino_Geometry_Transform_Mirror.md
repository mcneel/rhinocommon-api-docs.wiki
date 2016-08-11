# Transform.Mirror Method (Plane)
 

Constructs a new Mirror transformation.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Transform Mirror(
	Plane mirrorPlane
)
```

**VB**<br />
``` VB
Public Shared Function Mirror ( 
	mirrorPlane As Plane
) As Transform
```


#### Parameters
&nbsp;<dl><dt>mirrorPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane that defines the mirror orientation and position.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which mirrors geometry in a specified plane.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Mirror">Mirror Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />