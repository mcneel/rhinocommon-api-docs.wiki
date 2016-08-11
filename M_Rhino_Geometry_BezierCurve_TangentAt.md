# BezierCurve.TangentAt Method 
 

Evaluates the unit tangent vector at a curve parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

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
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Evaluation parameter.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />Unit tangent vector of the curve at the parameter t.

## Remarks
No error handling.

## See Also


#### Reference
<a href="T_Rhino_Geometry_BezierCurve">BezierCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />