# Curve.IsContinuous Method 
 

Test continuity at a curve parameter value.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsContinuous(
	Continuity continuityType,
	double t
)
```

**VB**<br />
``` VB
Public Function IsContinuous ( 
	continuityType As Continuity,
	t As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>continuityType</dt><dd>Type: <a href="T_Rhino_Geometry_Continuity">Rhino.Geometry.Continuity</a><br />Type of continuity to test for.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the curve has at least the c type continuity at the parameter t.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />