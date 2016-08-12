# Quaternion.CrossProduct Method 
 

Computes the vector cross product of p and q = (0,x,y,z), 
where (x,y,z) = <a href="M_Rhino_Geometry_Vector3d_CrossProduct">CrossProduct</a>(p.<a href="P_Rhino_Geometry_Quaternion_Vector">Vector</a>,q.<a href="P_Rhino_Geometry_Quaternion_Vector">Vector</a>).

This <b>is not the same</b> as the quaternion product p*q.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Quaternion CrossProduct(
	Quaternion p,
	Quaternion q
)
```

**VB**<br />
``` VB
Public Shared Function CrossProduct ( 
	p As Quaternion,
	q As Quaternion
) As Quaternion
```


#### Parameters
&nbsp;<dl><dt>p</dt><dd>Type: <a href="T_Rhino_Geometry_Quaternion">Rhino.Geometry.Quaternion</a><br />A quaternion.</dd><dt>q</dt><dd>Type: <a href="T_Rhino_Geometry_Quaternion">Rhino.Geometry.Quaternion</a><br />Another quaternion.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Quaternion">Quaternion</a><br />A new quaternion.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />