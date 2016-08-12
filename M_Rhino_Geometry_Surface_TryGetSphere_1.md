# Surface.TryGetSphere Method (Sphere, Double)
 

Test a surface to see if it is a portion of a sphere and return the sphere.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetSphere(
	out Sphere sphere,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function TryGetSphere ( 
	<OutAttribute> ByRef sphere As Sphere,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>sphere</dt><dd>Type: <a href="T_Rhino_Geometry_Sphere">Rhino.Geometry.Sphere</a><br />On success, the sphere parameters are filled in.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the surface is a portion of a sphere.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_TryGetSphere">TryGetSphere Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />