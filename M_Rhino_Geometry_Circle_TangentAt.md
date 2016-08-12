# Circle.TangentAt Method 
 

Circles use trigonometric parameterization: t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Vector3d TangentAt(
	double t
)
```

**VB**<br />
``` VB
Public Function TangentAt ( 
	t As Double
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter of tangent to evaluate.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />The tangent at the circle at the given parameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />