# Quaternion.MatrixForm Method 
 

Returns 4x4 real valued matrix form of the quaternion a b c d -b a -d c -c d a -b -d -c b a which has the same arithmetic properties as the quaternion.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Transform MatrixForm()
```

**VB**<br />
``` VB
Public Function MatrixForm As Transform
```


#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transform value.

## Remarks
Do not confuse this with the rotation defined by the quaternion. This function will only be interesting to math nerds and is not useful in rendering or animation applications.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />