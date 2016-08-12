# PolyCurve.PolyCurveParameter Method 
 

Converts a segment curve parameter to a polycurve parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double PolyCurveParameter(
	int segmentIndex,
	double segmentCurveParameter
)
```

**VB**<br />
``` VB
Public Function PolyCurveParameter ( 
	segmentIndex As Integer,
	segmentCurveParameter As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>segmentIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of segment.</dd><dt>segmentCurveParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on segment.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Polycurve evaluation parameter or UnsetValue if the polycurve curve parameter could not be computed.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />