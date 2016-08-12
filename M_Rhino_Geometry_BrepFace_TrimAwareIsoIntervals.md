# BrepFace.TrimAwareIsoIntervals Method 
 

Gets intervals where the iso curve exists on a BrepFace (trimmed surface)

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Interval[] TrimAwareIsoIntervals(
	int direction,
	double constantParameter
)
```

**VB**<br />
``` VB
Public Function TrimAwareIsoIntervals ( 
	direction As Integer,
	constantParameter As Double
) As Interval()
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Direction of isocurve. 
0 = Isocurve connects all points with a constant U value.

1 = Isocurve connects all points with a constant V value.</dd><dt>constantParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Surface parameter that remains identical along the isocurves.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a>[]<br />If direction = 0, the parameter space iso interval connects the 2d points (intervals[i][0],iso_constant) and (intervals[i][1],iso_constant). If direction = 1, the parameter space iso interval connects the 2d points (iso_constant,intervals[i][0]) and (iso_constant,intervals[i][1]).

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />