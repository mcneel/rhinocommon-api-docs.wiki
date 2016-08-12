# Quaternion.SetRotation Method (Plane, Plane)
 

Sets the quaternion to the unit quaternion which rotates plane0.xaxis to plane1.xaxis, plane0.yaxis to plane1.yaxis, and plane0.zaxis to plane1.zaxis.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SetRotation(
	Plane plane0,
	Plane plane1
)
```

**VB**<br />
``` VB
Public Sub SetRotation ( 
	plane0 As Plane,
	plane1 As Plane
)
```


#### Parameters
&nbsp;<dl><dt>plane0</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The "from" rotation plane. Origin point is ignored.</dd><dt>plane1</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The "to" rotation plane. Origin point is ignored.</dd></dl>

## Remarks
The plane origins are ignored

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="Overload_Rhino_Geometry_Quaternion_SetRotation">SetRotation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />