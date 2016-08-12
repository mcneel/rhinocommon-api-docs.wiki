# Surface.TryGetTorus Method (Torus, Double)
 

Tests a surface to see if it is a portion of a torus and returns the torus.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool TryGetTorus(
	out Torus torus,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function TryGetTorus ( 
	<OutAttribute> ByRef torus As Torus,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>torus</dt><dd>Type: <a href="T_Rhino_Geometry_Torus">Rhino.Geometry.Torus</a><br />On success, the torus parameters are filled in.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use when checking.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the surface is a portion of a torus.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_TryGetTorus">TryGetTorus Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />