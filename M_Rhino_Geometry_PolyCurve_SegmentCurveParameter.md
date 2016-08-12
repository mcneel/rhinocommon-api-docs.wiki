# PolyCurve.SegmentCurveParameter Method 
 

Converts a polycurve parameter to a segment curve parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double SegmentCurveParameter(
	double polycurveParameter
)
```

**VB**<br />
``` VB
Public Function SegmentCurveParameter ( 
	polycurveParameter As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>polycurveParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on PolyCurve to convert.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Segment curve evaluation parameter or UnsetValue if the segment curve parameter could not be computed.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />