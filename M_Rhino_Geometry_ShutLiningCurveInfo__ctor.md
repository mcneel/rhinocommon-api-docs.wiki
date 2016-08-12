# ShutLiningCurveInfo Constructor 
 

Creates a new instance of the ShutLining curve information class.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ShutLiningCurveInfo(
	Curve curve,
	double radius,
	int profile,
	bool pull,
	bool isBump,
	IEnumerable<Interval> curveIntervals = null,
	bool enabled = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	curve As Curve,
	radius As Double,
	profile As Integer,
	pull As Boolean,
	isBump As Boolean,
	Optional curveIntervals As IEnumerable(Of Interval) = Nothing,
	Optional enabled As Boolean = true
)
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The profile curve.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The profile radius.</dd><dt>profile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The profile type.</dd><dt>pull</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if the curve should be pulled.</dd><dt>isBump</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if profile constitutes a bump. See Rhino's Help for more information.</dd><dt>curveIntervals (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Interval">Interval</a>)<br />The parts of the curve to use as profiles.</dd><dt>enabled (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, this curve is active.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If curve is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ShutLiningCurveInfo">ShutLiningCurveInfo Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />