# Polyline.BreakAtAngles Method 
 

Breaks this polyline into sections at sharp kinks. Closed polylines will also be broken at the first and last vertex.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Polyline[] BreakAtAngles(
	double angle
)
```

**VB**<br />
``` VB
Public Function BreakAtAngles ( 
	angle As Double
) As Polyline()
```


#### Parameters
&nbsp;<dl><dt>angle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angle (in radians) between adjacent segments for a break to occur.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Polyline">Polyline</a>[]<br />An array of polyline segments, or null on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />