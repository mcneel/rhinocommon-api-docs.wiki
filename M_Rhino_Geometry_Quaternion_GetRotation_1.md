# Quaternion.GetRotation Method (Double, Vector3d)
 

Returns the rotation defined by the quaternion.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool GetRotation(
	out double angle,
	out Vector3d axis
)
```

**VB**<br />
``` VB
Public Function GetRotation ( 
	<OutAttribute> ByRef angle As Double,
	<OutAttribute> ByRef axis As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>angle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />An angle in radians.</dd><dt>axis</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />unit axis of rotation of 0 if (b,c,d) is the zero vector.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the operation succeeded; otherwise, false.

## Remarks
If the quaternion is not unitized, the rotation of its unitized form is returned.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="Overload_Rhino_Geometry_Quaternion_GetRotation">GetRotation Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />