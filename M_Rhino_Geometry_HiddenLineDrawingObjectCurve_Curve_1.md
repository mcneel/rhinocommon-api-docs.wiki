# HiddenLineDrawingObjectCurve.Curve Method (Double, Int32)
 

Returns the HiddenLineDrawingCurve object containing parameter 't'.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public HiddenLineDrawingSegment Curve(
	double t,
	int side
)
```

**VB**<br />
``` VB
Public Function Curve ( 
	t As Double,
	side As Integer
) As HiddenLineDrawingSegment
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The parameter.</dd><dt>side</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Determines which side to return at breakpoints, where: 0 - default, <0 - curve that contains an interval [t-, t], for some t- < t, >0 - curve that contains an interval [t, t+], for some t+ > t.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_HiddenLineDrawingSegment">HiddenLineDrawingSegment</a><br />The HiddenLineDrawingCurve object if successful.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawingObjectCurve">HiddenLineDrawingObjectCurve Class</a><br /><a href="Overload_Rhino_Geometry_HiddenLineDrawingObjectCurve_Curve">Curve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />