# PolyCurve.SegmentIndex Method 
 

Finds the segment used for evaluation at polycurve_parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int SegmentIndex(
	double polycurveParameter
)
```

**VB**<br />
``` VB
Public Function SegmentIndex ( 
	polycurveParameter As Double
) As Integer
```


#### Parameters
&nbsp;<dl><dt>polycurveParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on polycurve for segment lookup.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of the segment used for evaluation at polycurve_parameter. If polycurve_parameter < Domain.Min(), then 0 is returned. If polycurve_parameter > Domain.Max(), then Count()-1 is returned.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />