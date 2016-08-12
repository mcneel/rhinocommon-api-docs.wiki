# Circle.DerivativeAt Method 
 

Determines the value of the Nth derivative at a parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Vector3d DerivativeAt(
	int derivative,
	double t
)
```

**VB**<br />
``` VB
Public Function DerivativeAt ( 
	derivative As Integer,
	t As Double
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>derivative</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Which order of derivative is wanted.</dd><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter to evaluate derivative. Valid values are 0, 1, 2 and 3.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />The derivative of the circle at the given parameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />