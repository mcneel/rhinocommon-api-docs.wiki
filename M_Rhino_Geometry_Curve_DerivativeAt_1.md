# Curve.DerivativeAt Method (Double, Int32, CurveEvaluationSide)
 

Evaluate the derivatives at the specified curve parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Vector3d[] DerivativeAt(
	double t,
	int derivativeCount,
	CurveEvaluationSide side
)
```

**VB**<br />
``` VB
Public Function DerivativeAt ( 
	t As Double,
	derivativeCount As Integer,
	side As CurveEvaluationSide
) As Vector3d()
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Curve parameter to evaluate.</dd><dt>derivativeCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of derivatives to evaluate, must be at least 0.</dd><dt>side</dt><dd>Type: <a href="T_Rhino_Geometry_CurveEvaluationSide">Rhino.Geometry.CurveEvaluationSide</a><br />Side of parameter to evaluate. If the parameter is at a kink, it makes a big difference whether the evaluation is from below or above.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a>[]<br />An array of vectors that represents all the derivatives starting at zero.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_DerivativeAt">DerivativeAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />