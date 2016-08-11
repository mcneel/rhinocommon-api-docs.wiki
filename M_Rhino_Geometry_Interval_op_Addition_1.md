# Interval.Addition Operator (Double, Interval)
 

Shifts an interval by a specific amount (addition).

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Interval operator +(
	double number,
	Interval interval
)
```

**VB**<br />
``` VB
Public Shared Operator + ( 
	number As Double,
	interval As Interval
) As Interval
```


#### Parameters
&nbsp;<dl><dt>number</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The shifting value.</dd><dt>interval</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The interval to be used as a base.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />A new interval where T0 and T1 are summed with number.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="Overload_Rhino_Geometry_Interval_op_Addition">Addition Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />