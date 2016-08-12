# Surface.TryGetCylinder Method (Cylinder, Double)
 

Tests a surface to see if it is a portion of a cylinder and return the cylinder.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetCylinder(
	out Cylinder cylinder,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function TryGetCylinder ( 
	<OutAttribute> ByRef cylinder As Cylinder,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>cylinder</dt><dd>Type: <a href="T_Rhino_Geometry_Cylinder">Rhino.Geometry.Cylinder</a><br />On success, the cylinder parameters are filled in.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the surface is a portion of a cylinder.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_TryGetCylinder">TryGetCylinder Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />