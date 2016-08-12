# Vector3d.PerpendicularTo Method 
 

Sets this vector to be perpendicular to another vector. Result is not unitized.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool PerpendicularTo(
	Vector3d other
)
```

**VB**<br />
``` VB
Public Function PerpendicularTo ( 
	other As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Vector to use as guide.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false if input vector is zero or invalid.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />