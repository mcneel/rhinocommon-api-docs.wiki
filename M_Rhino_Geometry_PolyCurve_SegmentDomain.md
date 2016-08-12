# PolyCurve.SegmentDomain Method 
 

Returns the polycurve subdomain assigned to a segment curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Interval SegmentDomain(
	int segmentIndex
)
```

**VB**<br />
``` VB
Public Function SegmentDomain ( 
	segmentIndex As Integer
) As Interval
```


#### Parameters
&nbsp;<dl><dt>segmentIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of segment.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />The polycurve subdomain assigned to a segment curve. Returns Interval.Unset if segment_index < 0 or segment_index >= Count().

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />