# Surface.IsContinuous Method 
 

Tests continuity at a surface parameter value.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsContinuous(
	Continuity continuityType,
	double u,
	double v
)
```

**VB**<br />
``` VB
Public Function IsContinuous ( 
	continuityType As Continuity,
	u As Double,
	v As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>continuityType</dt><dd>Type: <a href="T_Rhino_Geometry_Continuity">Rhino.Geometry.Continuity</a><br />The continuity type to sample.</dd><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Surface u parameter to test.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Surface v parameter to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the surface has at least the specified continuity at the (u,v) parameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />