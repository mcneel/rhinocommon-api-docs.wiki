# Curve.IsClosable Method (Double, Double, Double)
 

Decide if it makes sense to close off this curve by moving the endpoint to the start based on start-end gap size and length of curve as approximated by chord defined by 6 points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool IsClosable(
	double tolerance,
	double minimumAbsoluteSize,
	double minimumRelativeSize
)
```

**VB**<br />
``` VB
Public Function IsClosable ( 
	tolerance As Double,
	minimumAbsoluteSize As Double,
	minimumRelativeSize As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Maximum allowable distance between start and end. If start - end gap is greater than tolerance, this function will return false.</dd><dt>minimumAbsoluteSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If greater than 0.0 and none of the interior sampled points are at least minimumAbsoluteSize from start, this function will return false.</dd><dt>minimumRelativeSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If greater than 1.0 and chord length is less than minimumRelativeSize*gap, this function will return false.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if start and end points are close enough based on above conditions.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_IsClosable">IsClosable Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />