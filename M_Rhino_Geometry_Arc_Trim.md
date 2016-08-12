# Arc.Trim Method 
 

Sets arc's angle domain (in radians) as a subdomain of the circle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Trim(
	Interval domain
)
```

**VB**<br />
``` VB
Public Function Trim ( 
	domain As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />0 < domain[1] - domain[0] <= 2.0 * RhinoMath.Pi.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />