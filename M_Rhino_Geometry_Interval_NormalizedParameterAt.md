# Interval.NormalizedParameterAt Method 
 

Converts interval value, or pair of values, to normalized parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double NormalizedParameterAt(
	double intervalParameter
)
```

**VB**<br />
``` VB
Public Function NormalizedParameterAt ( 
	intervalParameter As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>intervalParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="intervalParameter"/> documentation for "M:Rhino.Geometry.Interval.NormalizedParameterAt(System.Double)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Normalized parameter x so that min*(1.0-x) + max*x = intervalParameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><referenceLink target="" qualified="true">ParameterAt</referenceLink><br />