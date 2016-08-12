# Interval.NormalizedIntervalAt Method 
 

Converts interval value, or pair of values, to normalized parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Interval NormalizedIntervalAt(
	Interval intervalParameter
)
```

**VB**<br />
``` VB
Public Function NormalizedIntervalAt ( 
	intervalParameter As Interval
) As Interval
```


#### Parameters
&nbsp;<dl><dt>intervalParameter</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />\[Missing <param name="intervalParameter"/> documentation for "M:Rhino.Geometry.Interval.NormalizedIntervalAt(Rhino.Geometry.Interval)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />Normalized parameter x so that min*(1.0-x) + max*x = intervalParameter.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><referenceLink target="" qualified="true">ParameterAt</referenceLink><br />