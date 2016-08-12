# Interval.ParameterAt Method 
 

Converts normalized parameter to interval value, or pair of values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double ParameterAt(
	double normalizedParameter
)
```

**VB**<br />
``` VB
Public Function ParameterAt ( 
	normalizedParameter As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>normalizedParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="normalizedParameter"/> documentation for "M:Rhino.Geometry.Interval.ParameterAt(System.Double)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Interval parameter min*(1.0-normalizedParameter) + max*normalizedParameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><referenceLink target="" qualified="true">NormalizedParameterAt</referenceLink><br />