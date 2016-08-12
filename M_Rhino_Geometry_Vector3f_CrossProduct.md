# Vector3f.CrossProduct Method 
 

Computes the cross product (or vector product, or exterior product) of two vectors. 
This operation is not commutative.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3f CrossProduct(
	Vector3f a,
	Vector3f b
)
```

**VB**<br />
``` VB
Public Shared Function CrossProduct ( 
	a As Vector3f,
	b As Vector3f
) As Vector3f
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />First vector.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3f">Rhino.Geometry.Vector3f</a><br />Second vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3f">Vector3f</a><br />A new vector that is perpendicular to both a and b, 
has Length == a.Length * b.Length and

with a result that is oriented following the right hand rule.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />