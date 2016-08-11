# Interval.Subtraction Operator (Interval, Double)
 

Shifts an interval by a specific amount (subtraction).

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Interval operator -(
	Interval interval,
	double number
)
```

**VB**<br />
``` VB
Public Shared Operator - ( 
	interval As Interval,
	number As Double
) As Interval
```


#### Parameters
&nbsp;<dl><dt>interval</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The base interval (minuend).</dd><dt>number</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The shifting value to be subtracted (subtrahend).</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />A new interval with [T0-number, T1-number].

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="Overload_Rhino_Geometry_Interval_op_Subtraction">Subtraction Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />