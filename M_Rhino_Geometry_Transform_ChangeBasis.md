# Transform.ChangeBasis Method (Plane, Plane)
 

Computes a change of basis transformation. A basis change is essentially a remapping of geometry from one coordinate system to another.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform ChangeBasis(
	Plane plane0,
	Plane plane1
)
```

**VB**<br />
``` VB
Public Shared Function ChangeBasis ( 
	plane0 As Plane,
	plane1 As Plane
) As Transform
```


#### Parameters
&nbsp;<dl><dt>plane0</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Coordinate system in which the geometry is currently described.</dd><dt>plane1</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Target coordinate system in which we want the geometry to be described.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix which orients geometry from one coordinate system to another on success. Transform.Unset on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_ChangeBasis">ChangeBasis Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />