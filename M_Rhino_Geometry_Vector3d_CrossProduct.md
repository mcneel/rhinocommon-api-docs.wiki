# Vector3d.CrossProduct Method 
 

Computes the cross product (or vector product, or exterior product) of two vectors. 
This operation is not commutative.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Vector3d CrossProduct(
	Vector3d a,
	Vector3d b
)
```

**VB**<br />
``` VB
Public Shared Function CrossProduct ( 
	a As Vector3d,
	b As Vector3d
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />First vector.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Second vector.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />A new vector that is perpendicular to both a and b, 
has Length == a.Length * b.Length and

with a result that is oriented following the right hand rule.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />