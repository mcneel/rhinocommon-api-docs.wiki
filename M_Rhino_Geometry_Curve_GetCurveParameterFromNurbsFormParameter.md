# Curve.GetCurveParameterFromNurbsFormParameter Method 
 

Convert a NURBS curve parameter to a curve parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool GetCurveParameterFromNurbsFormParameter(
	double nurbsParameter,
	out double curveParameter
)
```

**VB**<br />
``` VB
Public Function GetCurveParameterFromNurbsFormParameter ( 
	nurbsParameter As Double,
	<OutAttribute> ByRef curveParameter As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>nurbsParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Nurbs form parameter.</dd><dt>curveParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Curve parameter.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Remarks
If HasNurbForm returns 2, this function converts the curve parameter to the NURBS curve parameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />