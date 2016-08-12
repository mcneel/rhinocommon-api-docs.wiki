# Curve.GetPerpendicularFrames Method 
 

Gets a collection of perpendicular frames along the curve. Perpendicular frames are also known as 'Zero-twisting frames' and they minimize rotation from one frame to the next.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Plane[] GetPerpendicularFrames(
	IEnumerable<double> parameters
)
```

**VB**<br />
``` VB
Public Function GetPerpendicularFrames ( 
	parameters As IEnumerable(Of Double)
) As Plane()
```


#### Parameters
&nbsp;<dl><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />A collection of <i>strictly increasing</i> curve parameters to place perpendicular frames on.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Plane">Plane</a>[]<br />An array of perpendicular frames on success or null on failure.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Thrown when the curve parameters are not increasing.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />