# Interval.ParameterIntervalAt Method 
 

Converts normalized parameter to interval value, or pair of values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Interval ParameterIntervalAt(
	Interval normalizedInterval
)
```

**VB**<br />
``` VB
Public Function ParameterIntervalAt ( 
	normalizedInterval As Interval
) As Interval
```


#### Parameters
&nbsp;<dl><dt>normalizedInterval</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />\[Missing <param name="normalizedInterval"/> documentation for "M:Rhino.Geometry.Interval.ParameterIntervalAt(Rhino.Geometry.Interval)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />Interval parameter min*(1.0-normalizedParameter) + max*normalized_paramete.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><referenceLink target="" qualified="true">NormalizedParameterAt</referenceLink><br />