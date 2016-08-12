# Interpolator.InterpolateNearestNeighbour Method 
 

Sample the list of numbers with Nearest Neighbour interpolation.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double InterpolateNearestNeighbour(
	double t
)
```

**VB**<br />
``` VB
Public Function InterpolateNearestNeighbour ( 
	t As Double
) As Double
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter to sample at. The integer portion of the parameter indicates the index of the left-hand value. If this Interpolator is cyclical, parameters will be wrapped.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The sampled value at t.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interpolator">Interpolator Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />