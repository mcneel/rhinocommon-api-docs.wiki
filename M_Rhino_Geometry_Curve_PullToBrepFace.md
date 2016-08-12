# Curve.PullToBrepFace Method (BrepFace, Double)
 

Pulls this curve to a brep face and returns the result of that operation.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve[] PullToBrepFace(
	BrepFace face,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function PullToBrepFace ( 
	face As BrepFace,
	tolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>face</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />A brep face.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance value.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array containing the resulting curves after pulling. This array could be empty.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If face is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_PullToBrepFace">PullToBrepFace Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />