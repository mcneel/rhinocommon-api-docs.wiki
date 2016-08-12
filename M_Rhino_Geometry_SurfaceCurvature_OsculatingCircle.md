# SurfaceCurvature.OsculatingCircle Method 
 

Computes the osculating circle along the given direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Circle OsculatingCircle(
	int direction
)
```

**VB**<br />
``` VB
Public Function OsculatingCircle ( 
	direction As Integer
) As Circle
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Direction index, valid values are 0 and 1.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Circle">Circle</a><br />The osculating circle in the given direction or Circle.Unset on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_SurfaceCurvature">SurfaceCurvature Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />