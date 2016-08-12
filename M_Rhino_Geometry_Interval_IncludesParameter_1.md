# Interval.IncludesParameter Method (Double, Boolean)
 

Tests a parameter for Interval inclusion.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IncludesParameter(
	double t,
	bool strict
)
```

**VB**<br />
``` VB
Public Function IncludesParameter ( 
	t As Double,
	strict As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter to test.</dd><dt>strict</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the parameter must be fully on the inside of the Interval.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if t is contained within the limits of this Interval.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="Overload_Rhino_Geometry_Interval_IncludesParameter">IncludesParameter Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />